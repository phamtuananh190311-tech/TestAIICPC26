# =====================================================================
#  XEM VIDEO TỪNG KHUNG HÌNH + PHÂN TÍCH BẰNG AI (tkinter)
#  Cài thư viện:  pip install opencv-python pillow openai
#  Chạy:          python xem_video_tkinter.py
# =====================================================================
import os
import base64
import threading
import tkinter as tk
from tkinter import ttk, filedialog, messagebox, scrolledtext

try:
    import cv2
    from PIL import Image, ImageTk
except ImportError:
    raise SystemExit("Thiếu thư viện. Hãy gõ:  pip install opencv-python pillow openai")

TEN_MODEL = "gpt-6.1-terra"     # ← đổi tên mô hình ở đây nếu cần
MAX_ANH_GUI = 30                # số ảnh tối đa gửi cho AI


class TrinhXemVideo(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Pack & Check - Xem video từng khung hình")
        self.geometry("1280x780")
        self.minsize(1000, 640)

        self.video = None
        self.duong_video = ""
        self.fps = 25.0
        self.tong_khung = 0
        self.khung_hien_tai = 0
        self.dang_phat = False
        self.anh_tk = None
        self.khung_goc = None          # ảnh BGR của khung đang xem
        self.dang_keo_thanh = False

        self._dung_giao_dien()
        self._gan_phim_tat()

    # ------------------------------------------------------------------
    #  GIAO DIỆN
    # ------------------------------------------------------------------
    def _dung_giao_dien(self):
        thanh_tren = ttk.Frame(self, padding=6)
        thanh_tren.pack(fill="x")
        ttk.Button(thanh_tren, text="Chọn video...", command=self.chon_video).pack(side="left")
        self.nhan_ten = ttk.Label(thanh_tren, text="  Chưa chọn video", anchor="w")
        self.nhan_ten.pack(side="left", fill="x", expand=True)

        giua = ttk.Frame(self)
        giua.pack(fill="both", expand=True)

        # --- bên trái: khung hình + điều khiển ---
        trai = ttk.Frame(giua)
        trai.pack(side="left", fill="both", expand=True)

        self.canvas = tk.Canvas(trai, bg="#0a1628", highlightthickness=0)
        self.canvas.pack(fill="both", expand=True, padx=6, pady=(0, 4))
        self.canvas.bind("<Configure>", lambda e: self.ve_khung())

        self.thanh = ttk.Scale(trai, from_=0, to=1, orient="horizontal", command=self._khi_keo)
        self.thanh.pack(fill="x", padx=8)
        self.thanh.bind("<ButtonPress-1>", lambda e: setattr(self, "dang_keo_thanh", True))
        self.thanh.bind("<ButtonRelease-1>", self._tha_thanh)

        self.nhan_thongtin = ttk.Label(trai, text="Khung 0 / 0   |   00:00.00 / 00:00.00", font=("Segoe UI", 11, "bold"))
        self.nhan_thongtin.pack(pady=2)

        nut = ttk.Frame(trai, padding=4)
        nut.pack()
        for chu, lenh in [
            ("⏮ -1 giây", lambda: self.nhay(-int(self.fps))),
            ("◀ -10 khung", lambda: self.nhay(-10)),
            ("◀ Khung trước", lambda: self.nhay(-1)),
        ]:
            ttk.Button(nut, text=chu, command=lenh).pack(side="left", padx=2)
        self.nut_phat = ttk.Button(nut, text="▶ Phát", width=9, command=self.bat_tat_phat)
        self.nut_phat.pack(side="left", padx=6)
        for chu, lenh in [
            ("Khung sau ▶", lambda: self.nhay(1)),
            ("+10 khung ▶", lambda: self.nhay(10)),
            ("+1 giây ⏭", lambda: self.nhay(int(self.fps))),
        ]:
            ttk.Button(nut, text=chu, command=lenh).pack(side="left", padx=2)

        nut2 = ttk.Frame(trai, padding=(4, 0, 4, 6))
        nut2.pack()
        ttk.Button(nut2, text="Lưu khung hình này (.jpg)", command=self.luu_khung).pack(side="left", padx=4)
        ttk.Label(nut2, text="Nhảy tới khung số:").pack(side="left", padx=(16, 2))
        self.o_nhay = ttk.Entry(nut2, width=8)
        self.o_nhay.pack(side="left")
        self.o_nhay.bind("<Return>", lambda e: self.nhay_toi())
        ttk.Button(nut2, text="Đi", command=self.nhay_toi).pack(side="left", padx=2)
        ttk.Label(nut2, text="  Tốc độ phát:").pack(side="left", padx=(16, 2))
        self.chon_toc_do = ttk.Combobox(nut2, width=6, state="readonly", values=["0.25x", "0.5x", "1x", "2x", "4x"])
        self.chon_toc_do.set("1x")
        self.chon_toc_do.pack(side="left")

        # --- bên phải: AI ---
        phai = ttk.Frame(giua, padding=(0, 0, 6, 6), width=380)
        phai.pack(side="right", fill="y")
        phai.pack_propagate(False)
        ttk.Label(phai, text="PHÂN TÍCH BẰNG AI", font=("Segoe UI", 11, "bold")).pack(anchor="w")
        ttk.Label(phai, text="Khoá API (để trống nếu đã đặt biến OPENAI_API_KEY):", wraplength=360).pack(anchor="w", pady=(6, 0))
        self.o_khoa = ttk.Entry(phai, show="•")
        self.o_khoa.pack(fill="x")
        self.nut_ai = ttk.Button(phai, text="Phân tích video bằng AI", command=self.chay_ai)
        self.nut_ai.pack(fill="x", pady=6)
        self.nhan_ai = ttk.Label(phai, text="", foreground="#555")
        self.nhan_ai.pack(anchor="w")
        self.o_ketqua = scrolledtext.ScrolledText(phai, wrap="word", font=("Segoe UI", 10))
        self.o_ketqua.pack(fill="both", expand=True)

    def _gan_phim_tat(self):
        self.bind("<Left>", lambda e: self.nhay(-1))
        self.bind("<Right>", lambda e: self.nhay(1))
        self.bind("<Shift-Left>", lambda e: self.nhay(-10))
        self.bind("<Shift-Right>", lambda e: self.nhay(10))
        self.bind("<Up>", lambda e: self.nhay(int(self.fps)))
        self.bind("<Down>", lambda e: self.nhay(-int(self.fps)))
        self.bind("<space>", self._phim_cach)
        self.bind("<Home>", lambda e: self.di_toi(0))
        self.bind("<End>", lambda e: self.di_toi(self.tong_khung - 1))

    def _phim_cach(self, e):
        if isinstance(self.focus_get(), (ttk.Entry, tk.Entry)):
            return
        self.bat_tat_phat()

    # ------------------------------------------------------------------
    #  MỞ VIDEO
    # ------------------------------------------------------------------
    def chon_video(self):
        duong = filedialog.askopenfilename(
            title="Chọn video",
            filetypes=[("Video", "*.mp4 *.mov *.avi *.mkv *.wmv *.m4v"), ("Tất cả", "*.*")],
        )
        if duong:
            self.mo_video(duong)

    def mo_video(self, duong):
        self.dung_phat()
        if self.video is not None:
            self.video.release()
        v = cv2.VideoCapture(duong)
        if not v.isOpened():
            messagebox.showerror("Lỗi", "Không mở được video này.")
            return
        self.video = v
        self.duong_video = duong
        self.fps = v.get(cv2.CAP_PROP_FPS) or 25.0
        self.tong_khung = int(v.get(cv2.CAP_PROP_FRAME_COUNT))
        self.thanh.configure(to=max(1, self.tong_khung - 1))
        self.nhan_ten.config(text="  " + os.path.basename(duong))
        self.o_ketqua.delete("1.0", "end")
        self.nhan_ai.config(text="")
        self.di_toi(0)

    # ------------------------------------------------------------------
    #  ĐỌC VÀ VẼ KHUNG HÌNH
    # ------------------------------------------------------------------
    def di_toi(self, so_khung):
        if self.video is None:
            return
        so_khung = max(0, min(self.tong_khung - 1, int(so_khung)))
        self.video.set(cv2.CAP_PROP_POS_FRAMES, so_khung)
        ok, anh = self.video.read()
        if not ok:
            return
        self.khung_hien_tai = so_khung
        self.khung_goc = anh
        self.ve_khung()
        self._cap_nhat_nhan()

    def nhay(self, so_khung):
        if self.video is None:
            return
        self.di_toi(self.khung_hien_tai + so_khung)

    def nhay_toi(self):
        try:
            self.di_toi(int(self.o_nhay.get()))
        except ValueError:
            messagebox.showwarning("Chú ý", "Hãy nhập một số nguyên.")

    def ve_khung(self):
        if self.khung_goc is None:
            return
        cw, ch = max(self.canvas.winfo_width(), 50), max(self.canvas.winfo_height(), 50)
        h, w = self.khung_goc.shape[:2]
        tl = min(cw / w, ch / h)
        anh = cv2.resize(self.khung_goc, (max(1, int(w * tl)), max(1, int(h * tl))))
        anh = cv2.cvtColor(anh, cv2.COLOR_BGR2RGB)
        self.anh_tk = ImageTk.PhotoImage(Image.fromarray(anh))
        self.canvas.delete("all")
        self.canvas.create_image(cw // 2, ch // 2, image=self.anh_tk)

    @staticmethod
    def _dinh_dang_gio(giay):
        phut = int(giay // 60)
        return f"{phut:02d}:{giay - phut * 60:05.2f}"

    def _cap_nhat_nhan(self):
        giay = self.khung_hien_tai / self.fps
        tong = self.tong_khung / self.fps
        self.nhan_thongtin.config(
            text=f"Khung {self.khung_hien_tai + 1} / {self.tong_khung}   |   "
                 f"{self._dinh_dang_gio(giay)} / {self._dinh_dang_gio(tong)}"
        )
        if not self.dang_keo_thanh:
            self.thanh.set(self.khung_hien_tai)

    # ------------------------------------------------------------------
    #  THANH TRƯỢT
    # ------------------------------------------------------------------
    def _khi_keo(self, gia_tri):
        if self.dang_keo_thanh and self.video is not None:
            self.di_toi(float(gia_tri))

    def _tha_thanh(self, e):
        self.dang_keo_thanh = False
        if self.video is not None:
            self.di_toi(self.thanh.get())

    # ------------------------------------------------------------------
    #  PHÁT / DỪNG
    # ------------------------------------------------------------------
    def bat_tat_phat(self):
        if self.video is None:
            return
        if self.dang_phat:
            self.dung_phat()
        else:
            self.dang_phat = True
            self.nut_phat.config(text="⏸ Dừng")
            self._vong_phat()

    def dung_phat(self):
        self.dang_phat = False
        self.nut_phat.config(text="▶ Phát")

    def _vong_phat(self):
        if not self.dang_phat:
            return
        if self.khung_hien_tai >= self.tong_khung - 1:
            self.dung_phat()
            return
        ok, anh = self.video.read()          # đọc tiếp, không cần set lại vị trí
        if not ok:
            self.dung_phat()
            return
        self.khung_hien_tai += 1
        self.khung_goc = anh
        self.ve_khung()
        self._cap_nhat_nhan()
        toc_do = float(self.chon_toc_do.get().replace("x", ""))
        cho = max(1, int(1000 / (self.fps * toc_do)))
        self.after(cho, self._vong_phat)

    # ------------------------------------------------------------------
    #  LƯU KHUNG HÌNH
    # ------------------------------------------------------------------
    def luu_khung(self):
        if self.khung_goc is None:
            return
        ten = os.path.splitext(os.path.basename(self.duong_video))[0]
        mac_dinh = f"{ten}_khung{self.khung_hien_tai + 1}.jpg"
        duong = filedialog.asksaveasfilename(defaultextension=".jpg", initialfile=mac_dinh,
                                             filetypes=[("JPEG", "*.jpg"), ("PNG", "*.png")])
        if duong:
            ok, buf = cv2.imencode(os.path.splitext(duong)[1] or ".jpg", self.khung_goc)
            if ok:
                buf.tofile(duong)            # tofile chạy được cả đường dẫn có dấu tiếng Việt
                messagebox.showinfo("Đã lưu", duong)

    # ------------------------------------------------------------------
    #  PHÂN TÍCH BẰNG AI
    # ------------------------------------------------------------------
    def chay_ai(self):
        if not self.duong_video:
            messagebox.showwarning("Chú ý", "Hãy chọn video trước.")
            return
        khoa = self.o_khoa.get().strip()
        if not khoa and not os.environ.get("OPENAI_API_KEY"):
            messagebox.showwarning("Thiếu khoá", "Hãy nhập khoá API hoặc đặt biến OPENAI_API_KEY.")
            return
        self.nut_ai.config(state="disabled")
        self.nhan_ai.config(text="Đang cắt ảnh và gửi cho AI... (chờ khoảng 10-60 giây)")
        self.o_ketqua.delete("1.0", "end")
        threading.Thread(target=self._luong_ai, args=(self.duong_video, khoa), daemon=True).start()

    def _luong_ai(self, duong, khoa):
        try:
            from openai import OpenAI
            v = cv2.VideoCapture(duong)         # dùng bộ đọc riêng, không ảnh hưởng ô xem video
            fps = v.get(cv2.CAP_PROP_FPS) or 25
            tong = int(v.get(cv2.CAP_PROP_FRAME_COUNT))
            buoc = max(int(fps), tong // MAX_ANH_GUI)
            anh_gui = []
            for i in range(0, tong, buoc):
                v.set(cv2.CAP_PROP_POS_FRAMES, i)
                ok, anh = v.read()
                if not ok:
                    break
                h, w = anh.shape[:2]
                if max(h, w) > 512:
                    tl = 512 / max(h, w)
                    anh = cv2.resize(anh, (int(w * tl), int(h * tl)))
                ok, buf = cv2.imencode(".jpg", anh)
                anh_gui.append((i / fps, base64.b64encode(buf).decode()))
            v.release()

            cau_hoi = [{"type": "input_text", "text":
                "Đây là các khung hình theo thứ tự thời gian của 1 video đóng gói hoặc mở hộp hàng.\n"
                "Hãy trả lời bằng tiếng Việt, ngắn gọn, theo mẫu:\n"
                "LOẠI VIDEO: đóng gói / mở hộp\n"
                "SẢN PHẨM: ...\n"
                "CÁC BƯỚC: (mỗi dòng: số giây – việc làm)\n"
                "BẤT THƯỜNG: (hàng hỏng, hàng bị lấy ra, che camera... nếu không có ghi 'không')\n"
                "KẾT LUẬN: BÌNH THƯỜNG / CẦN KIỂM TRA / CÓ VẤN ĐỀ\n"
                "Chỉ nói điều nhìn thấy rõ trong ảnh."}]
            for giay, b64 in anh_gui:
                cau_hoi.append({"type": "input_text", "text": f"{giay:.0f} giây:"})
                cau_hoi.append({"type": "input_image", "detail": "low",
                                "image_url": "data:image/jpeg;base64," + b64})

            client = OpenAI(api_key=khoa) if khoa else OpenAI()
            tra_loi = client.responses.create(model=TEN_MODEL, input=[{"role": "user", "content": cau_hoi}])
            van_ban = tra_loi.output_text
            file_kq = os.path.splitext(duong)[0] + "_ket_qua.txt"
            with open(file_kq, "w", encoding="utf-8") as f:
                f.write(van_ban)
            thong_bao = f"Xong. Đã lưu: {os.path.basename(file_kq)}  (token vào {tra_loi.usage.input_tokens}, ra {tra_loi.usage.output_tokens})"
            self.after(0, lambda: self._ai_xong(van_ban, thong_bao))
        except Exception as loi:
            self.after(0, lambda: self._ai_xong("", f"Lỗi: {loi}"))

    def _ai_xong(self, van_ban, thong_bao):
        self.o_ketqua.insert("1.0", van_ban)
        self.nhan_ai.config(text=thong_bao)
        self.nut_ai.config(state="normal")


if __name__ == "__main__":
    TrinhXemVideo().mainloop()

