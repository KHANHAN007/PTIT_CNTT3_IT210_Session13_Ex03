Câu 1:
Lỗi “TransientObjectException: object references an unsaved transient instance” xảy ra vì đối tượng PrescriptionDetail chưa được lưu nhưng lại được tham chiếu trong Prescription. Khi thiếu CascadeType.ALL, Hibernate không tự động lưu các đối tượng con nên gây ra lỗi.

Câu 2:
Sử dụng cascade = CascadeType.ALL để khi lưu hoặc xóa Prescription, các PrescriptionDetail liên quan cũng được xử lý tự động.

Câu 3:
Nên dùng FetchType.LAZY vì danh sách chi tiết đơn thuốc có thể lớn. Lazy giúp chỉ load dữ liệu khi cần, tránh tốn tài nguyên và tăng hiệu năng.


Flow khi save \
Prescription p = new Prescription();

PrescriptionDetail d1 = new PrescriptionDetail();
d1.setMedicineName("Paracetamol");
d1.setQuantity(2);
d1.setPrescription(p);

p.setDetails(List.of(d1));

session.save(p);