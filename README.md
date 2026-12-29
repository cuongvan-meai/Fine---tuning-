Mô hình giải thích AL/ML
nếu muốn chạy thì dùng môi trường trên gg colab để chạy model nhanh và tiết kiệm thời gian
# các xem và đánh giá model :

- có rất nhiều cách xem và đánh giá model 
- xem loss và xem đầu ra là cách phổ biến nhất
- cách xem model có học vẹt hay không (overfitting)
    - bằng cách xem loss giữa câu hỏi mới và câu hỏi đã được dùng để train model
    - bảng so sanh loss:
    
    |  | Câu đã học | Câu mới |
    | --- | --- | --- |
    | Model gốc | (1) | (2) |
    | Model train | (3) | (4) |
- nếu 3  mà nhỏ hơn 4 là tốt , nhưng còn trường hợp là nhỏ hơn nhưng mà chênh nhau quá lớn thì là model đã học vẹt ( tức là model không áp dụng được dataset trong trả lời câu hỏi mới)
- còn so 2 với 4 thì 2 phải nhỏ hơn 4 , bởi vì cả 2 đều là câu mới nhưng do 4(model train) đã được học nên sẽ có generalization : khả năng tổng quát hóa của model
- 1 với 3 là để xem model đã học được bao nhiêu từ cách tính loss : lấy loss model gốc - model train = model train học được bao nhiêu từ dataset càn lớn thì càng tốt nhưng mà nhiều quá thì sẽ bị dập khuân học vẹt nên cách chính xác nhất là so 3 với 4
