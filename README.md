# SCRACE Case 2 - Streamlit Web App

App này giúp tự động tạo kế hoạch giao xe CKD cho tháng mới dựa trên:

- File worksheet chính gồm đơn đặt hàng, kế hoạch sản xuất, bảng giá vận tải.
- File khung giờ đại lý, optional.

## Cách chạy local

```bash
pip install -r requirements.txt
streamlit run app.py
```

Sau đó mở link Streamlit, upload file Excel và bấm **Chạy tối ưu**.

## Logic chính

- Giao đủ 100% đơn đặt hàng theo dealer/model.
- Dùng toàn bộ supply trong input, gồm tồn tháng trước nếu có.
- FIFO theo model/SKU.
- Buffer 4 giờ làm việc thực tế sau xuất xưởng.
- Không xuất bãi Chủ nhật nếu bật constraint.
- Arrival trong cùng tháng nếu bật constraint.
- Chọn phương tiện theo bảng giá, có giá là có tuyến.
- Chi phí tính theo chuyến/full capacity, bao gồm slot rỗng.
- Không ghép đa đại lý mặc định; +300k/drop không phát sinh.

## Deploy nhanh trên Streamlit Community Cloud

1. Đưa `app.py`, `scrace_case2_auto_optimizer.py`, `requirements.txt` lên GitHub repo.
2. Vào Streamlit Community Cloud.
3. Chọn repo và main file `app.py`.
4. Deploy.

## File output

App xuất Excel final gồm các sheet như:

- `kế hoạch sản xuất`
- `Score_Dashboard`
- `Trip_Summary`
- `Dealer_Coverage`
- `FIFO_Check`
- `Price_Mode_Check`
- `Heijunka_Check`
- `Scenario_Tradeoff`
- `Algorithm_Notes`
- `Combine_Shipments_Module`
