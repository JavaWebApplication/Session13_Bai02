Phần 1 - Phân tích: Quy tắc ánh xạ trong Hibernate
1. Tại sao Hibernate bắt buộc phải có @Id?

Định danh duy nhất: Trong cơ chế ORM, mỗi đối tượng (Object) trong Java khi lưu xuống Database phải tương ứng với một bản ghi duy nhất. Annotation @Id dùng để đánh dấu trường đó là Khóa chính (Primary Key).

Quản lý thực thể: Hibernate sử dụng ID này để quản lý vòng đời của đối tượng (Persistence Context), giúp nó biết được khi nào cần thực hiện lệnh UPDATE (nếu ID đã tồn tại) hoặc INSERT (nếu ID chưa có). Thiếu @Id, Hibernate sẽ không biết dựa vào đâu để phân biệt các bản ghi, dẫn đến lỗi "No identifier specified for entity".

2. Cách cấu hình để tên bảng trong DB khác với tên Class trong Java?

Mặc định, Hibernate sẽ lấy tên Class làm tên bảng. Để đổi sang tên khác (ví dụ: đổi từ Medicine sang medicines), ní sử dụng annotation @Table.

Cú pháp: @Table(name = "tên_bảng_mong_muốn"). Annotation này được đặt ngay phía dưới @Entity.

Phần 2 - Thực thi: Sửa lại thực thể Medicine

package com.pharmacy.entity;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Entity
@Table(name = "medicines") // Yêu cầu: tên bảng là medicines viết thường, số nhiều
@Data // Tự động tạo Getter, Setter, toString (Nếu đã cài Lombok)
@NoArgsConstructor
@AllArgsConstructor
public class Medicine {

    @Id // Bắt buộc: Đánh dấu là khóa chính
    @GeneratedValue(strategy = GenerationType.IDENTITY) // Tùy chọn: Để DB tự tăng ID
    private Long id;

    @Column(name = "name", length = 200, nullable = false)
    private String name;

    @Column(name = "unit", length = 50)
    private String unit;

    // Nếu không dùng Lombok, ní nhớ bổ sung đầy đủ Getter/Setter tại đây nhé
}