# Dự án Thực hành
## So sánh Hiệu năng và Kiến trúc Pandas vs. PySpark trên Cụm Phân tán
### 1. Đặt vấn đề và Mục tiêu Dự án
#### 1.1. Bối cảnh
Trong các chương trước, sinh viên đã làm quen với việc thao tác dữ liệu dạng bảng bằng Pandas (xử lý trên bộ nhớ đơn máy) và PySpark DataFrame (xử lý phân tán).  
Mặc dù cú pháp của cả hai có những điểm tương đồng nhất định (như chọn cột, lọc dữ liệu, gom nhóm), nhưng kiến trúc bên dưới lại hoàn toàn khác biệt.    
#### 1.2. Mục tiêu dự án
Dự án này yêu cầu sinh viên xây dựng một luồng xử lý dữ liệu để tính toán "Doanh thu trung bình và thời gian di chuyển theo từng khung giờ trong ngày" từ bộ dữ liệu chuyến đi của Taxi. Qua đó, sinh viên sẽ đạt được các mục tiêu học tập sau:  
1. Phân biệt kiến trúc: Hiểu rõ giới hạn In-memory (bộ nhớ trong) của Pandas so với cơ chế Disk/RAM Distributed (phân tán) của Spark.  
2. Khác biệt cơ chế thực thi: Trải nghiệm sự khác biệt giữa Eager Execution (Thực thi ngay lập tức - Pandas) và Lazy Evaluation (Thực thi lười biếng - PySpark).  
3. Kỹ năng DevOps cơ bản: Tự thiết lập một cụm máy chủ ảo (Virtual Machine) kết nối mạng LAN để chạy Spark ở chế độ Standalone Cluster.  
#### 1.3. Nguồn dữ liệu
Sử dụng bộ dữ liệu mở NYC TLC Yellow Taxi Trip Records (định dạng Parquet).  
• Nguồn tải: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page   
• Quy mô thử nghiệm: * Pandas: Xử lý 1 tháng dữ liệu (khoảng 3-4 triệu dòng, ~50MB file Parquet, bung ra RAM ~500MB).     
  o PySpark: Xử lý 1-2 năm dữ liệu (khoảng 40-80 triệu dòng, ~1GB file Parquet, bung ra RAM > 5GB).    
2. Hướng dẫn Cài đặt Cụm Phân tán mô phỏng (Distributed Cluster Setup)  
Để thấy rõ sức mạnh của PySpark, quá trình thực thi không được chạy ở chế độ local[*]
(chỉ dùng tài nguyên của 1 máy), mà phải chạy trên một cụm gồm nhiều máy tính. Phần
này hướng dẫn sử dụng phần mềm ảo hóa (VMware/VirtualBox) hoặc mạng LAN thực
tế.
#### 2.1. Yêu cầu phần cứng và Mạng
• Máy chủ (Master Node): 1 máy ảo Ubuntu Linux (RAM 2GB, 2 CPU). Địa chỉ IP
giả định: 192.168.1.100.  
• Máy trạm (Worker Nodes): 2 máy ảo Ubuntu Linux (RAM 2GB, 2 CPU). Địa chỉ IP giả định: 192.168.1.101 (Worker 1) và 192.168.1.102 (Worker 2).  
• Cấu hình mạng: Đặt card mạng máy ảo ở chế độ Bridged Adapter để các máy
có thể ping và SSH lẫn nhau.  
#### 2.2. Các bước cài đặt (Thực hiện trên CẢ 3 máy)
Bước 1: Cấu hình phân giải tên miền nội bộ
Mở tệp /etc/hosts và thêm:   
192.168.1.100 spark-master  
192.168.1.101 spark-worker-1  
192.168.1.102 spark-worker-2   

Bước 2: Cài đặt Java và tải Spark  
Spark yêu cầu Java (JVM) để chạy.  
sudo apt update && sudo apt install openjdk-11-jdk -y  
<img width="1730" height="910" alt="image" src="https://github.com/user-attachments/assets/670058d2-22f1-4008-a401-5964a43bf4d6" />

wget [https://archive.apache.org/dist/spark/spark-3.4.1/spark-3.4.1-binhadoop3.tgz](https://archive.apache.org/dist/spark/spark-3.4.1/spark-3.4.1-binhadoop3.tgz)  
<img width="1735" height="916" alt="image" src="https://github.com/user-attachments/assets/5e43a003-9197-4d9d-883b-877ac929511e" />

tar -xvzf spark-3.4.1-bin-hadoop3.tgz  
sudo mv spark-3.4.1-bin-hadoop3 /opt/spark  
Bước 3: Cấu hình biến môi trường (~/.bashrc)  
export SPARK_HOME=/opt/spark  
export PATH=$PATH:$SPARK_HOME/bin:$SPARK_HOME/sbin  
