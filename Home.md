Welcome to the Ki-n-Th-c-V--Machine-Learning wiki!
# Parmater & Hypeparamater
## Parmater
- Tham số là những giá trị được sử dụng để điều chỉnh hoặc cấu hình một thuật toán hoặc mô hình học máy. Các tham số này có thể được học từ dữ liệu hoặc được đặt thủ công bởi người dùng.
Ví dụ: Trong mô hình hồi quy tuyến tính, tham số là các hệ số trọng số cho các biến đầu vào. Thay đổi giá trị của các tham số này sẽ ảnh hưởng đến đường thẳng hồi quy được sử dụng để dự đoán giá trị đầu ra.
 THAM SỐ LÀ NHỮNG TRỌNG SỐ SẼ THAY ĐỔI TRONG QUÁ TRÌNH HUẤN LUYỆN DỮ LIỆU 
vd: Loss, mAP, dfl, cls,...

## Hypeparamater
- Hyperparameter (hay siêu tham số) là một loại tham số đặc biệt trong học máy, có vai trò điều chỉnh và cấu hình quá trình học tập của mô hình. Khác với các tham số thông thường được học từ dữ liệu, hyperparameter được thiết lập thủ công bởi người dùng hoặc được tự động tối ưu hóa thông qua các phương pháp tìm kiếm tốt nhất.
Ví dụ : 
 Tốc độ học tập (learning rate): Quyết định tốc độ cập nhật các tham số của mô hình trong quá trình huấn luyện.
 Số lượng lớp ẩn (number of hidden layers): Xác định số lượng lớp ẩn trong mạng nơ-ron nhân tạo.
 Kích thước bộ nhớ đệm (batch size): Số lượng mẫu dữ liệu được xử lý cùng một lúc trong quá trình huấn luyện.
 SIÊU THAM SỐ LÀ NHỮNG CHỈ SỐ SẼ KHÔNG THAY ĐỔI TRONG QUÁ TRÌNH HUẤN LUYỆN DỮ LIỆU
vd: batch, epochs, unit,...


# Phương pháp đánh giá và Tiêu chí đánh giá 
## Phương pháp đánh giá 
- Phương pháp đánh giá: Là quy trình cụ thể được sử dụng để đo lường hiệu suất của mô hình học máy trên một tập dữ liệu nhất định. Nó bao gồm các bước như chia dữ liệu, tính toán các chỉ số đánh giá và thống kê kết quả.
- Phương pháp đánh giá sử dụng tiêu chí đánh giá để đo lường hiệu suất của mô hình. Mỗi phương pháp đánh giá có thể sử dụng một hoặc nhiều tiêu chí đánh giá khác nhau.
- Phương pháp đánh giá tốt cần đảm bảo tính tương quan, trung thực và khả năng khái quát hóa cao.
- Phương pháp đánh giá: Chia dữ liệu thành tập huấn luyện và tập kiểm tra, sau đó huấn luyện mô hình trên tập huấn luyện và đánh giá hiệu suất của mô hình trên tập kiểm tra. Một số phương pháp đánh giá phổ biến khác bao gồm cross-validation, bootstrap sampling, v.v.

## Tiêu chí đánh giá 
- Tiêu chí đánh giá: Là những thước đo cụ thể được sử dụng để đánh giá hiệu quả của mô hình học máy. Mỗi tiêu chí đánh giá tập trung vào một khía cạnh hiệu suất khác nhau của mô hình.
- Việc lựa chọn tiêu chí đánh giá phù hợp phụ thuộc vào loại bài toán và mục tiêu của việc đánh giá. Ví dụ, trong bài toán phân loại, ta có thể sử dụng các tiêu chí như độ chính xác (accuracy), độ nhạy (recall), độ chính xác (precision), v.v.
- Tiêu chí đánh giá: Độ chính xác (accuracy), độ nhạy (recall), độ chính xác (precision), F1-score, ROC curve, AUC, mean squared error (MSE), mean absolute error (MAE), v.v.

### Lựa chọn phương pháp đánh giá và tiêu chí đánh giá
- Việc lựa chọn phương pháp đánh giá và tiêu chí đánh giá phù hợp là rất quan trọng để đánh giá hiệu quả của mô hình học máy một cách chính xác và khách quan. 
- Một số yếu tố cần cân nhắc khi lựa chọn bao gồm:
     - Loại bài toán: Phân loại, hồi quy, xếp hạng, v.v.
     - Mục tiêu đánh giá: Đánh giá độ chính xác tổng thể, khả năng phát hiện sai sót, khả năng khái quát hóa, v.v.
     - Đặc điểm của dữ liệu: Kích thước dữ liệu, độ ồn, sự mất cân bằng lớp, v.v.

# Validation Set.
- chúng tôi không đo lường hiệu suất của chúng trên bộ thử nghiệm; Điều này sẽ thừa nhận khả năng các siêu tham số này chỉ hoạt động tốt cho bộ thử nghiệm nhưng không khái quát hóa để tiếp tục dữ liệu. Thay vào đó, chúng tôi giới thiệu tập dữ liệu thứ ba được gọi là validation set. Đối với mỗi lựa chọn siêu tham số, chúng tôi đào tạo mô hình liên quan bằng cách sử dụng bộ đào tạo và đánh giá hiệu suất trên validation set.. Cuối cùng, chúng tôi chọn mô hình hoạt động tốt nhất trên bộ xác thực và đo lường hiệu suất của nó trên bộ thử nghiệm. Về nguyên tắc, điều này sẽ đưa ra một ước tính hợp lý về hiệu suất thực sự.