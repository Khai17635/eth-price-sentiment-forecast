# Ethereum Price Forecasting with News Sentiment Analysis

Dự án phân tích cảm xúc tin tức tiền mã hóa kết hợp dự báo giá **Ethereum (ETH)** đa khung thời gian bằng các mô hình chuỗi thời gian và Deep Learning (**LSTM**, **Bi-LSTM**, **Transformer**, **Kalman Filter**) trên **Google Colab**.

## Tổng quan dự án

- **Dữ liệu giá ETH (`ethereum.csv`):** Dữ liệu lịch sử giá Ethereum theo thời gian (Open, High, Low, Close, Volume...).
- **Dữ liệu tin tức (`cryptonews.csv`):** Các bài viết/tin tức thị trường tiền mã hóa được tính điểm cảm xúc bằng **TextBlob** và tổng hợp theo mốc thời gian để làm đặc trưng đầu vào cho mô hình dự báo.
- **Khám phá & mô hình hóa:** Phân tích xu hướng giá, kiểm định chuỗi thời gian (ACF/PACF, tính dừng), kết hợp chỉ báo cảm xúc tin tức và huấn luyện/đánh giá các mô hình dự báo.

