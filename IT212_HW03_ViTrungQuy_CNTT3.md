1. Phân tích lý do Prompt thô "Mã này bị lỗi gì?" dễ bỏ sót lỗi
Việc sử dụng một prompt quá ngắn và chung chung cho một đoạn mã không có lỗi cú pháp tiềm ẩn nhiều rủi ro khi làm việc với AI:

Thiếu điểm neo kiểm thử (Test Cases): Đoạn mã Java trên hoàn toàn hợp lệ về mặt cú pháp (Syntax) và không gây ra các lỗi sập chương trình (Runtime Exceptions) như tràn mảng hay con trỏ null. Nếu không đưa ra một ca kiểm thử cụ thể (ví dụ đầu vào là gì, đầu ra mong muốn là gì), AI có thể chỉ quét qua bề mặt mã nguồn và kết luận "Code không có lỗi" hoặc đưa ra những đề xuất tối ưu code không đúng trọng tâm.

Bỏ qua việc mô phỏng thực thi (Dry-run/Trace): Lỗi ở đây là lỗi logic nghiệp vụ. Khi bạn cung cấp một ca kiểm thử thất bại (ví dụ mảng {1, 2, 3, 4} lại trả về 1), bạn đang ép bộ não của AI phải thực hiện quá trình dò vết từng dòng code (trace code). Nhờ đó, AI sẽ nhận ra ngay ở vòng lặp đầu tiên khi i = 0 và j = 0, điều kiện arr[0] == arr[0] lập tức đúng, dẫn đến việc trả về kết quả sai.

2. Nội dung Prompt tối ưu mới thiết kế
Để khắc phục vấn đề trên, prompt cần được cấu trúc lại như sau:

[Vai trò] Hãy đóng vai trò là một chuyên gia kiểm duyệt mã nguồn (Code Auditor).

[Ngữ cảnh] Tôi có một đoạn mã Java dùng để tìm phần tử trùng lặp đầu tiên trong một mảng số nguyên:

Java
public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}
Tuy nhiên, mã này đang bị lỗi logic. Cụ thể, khi tôi chạy ca kiểm thử với mảng {1, 2, 3, 4} (không có phần tử trùng lặp), thay vì trả về null, hàm lại luôn luôn trả về 1 (phần tử đầu tiên).

[Mục tiêu & Ràng buộc] > 1. Chỉ ra nguyên nhân gốc rễ gây ra lỗi logic này.
2. Sửa lại mã nguồn trên để khắc phục lỗi. Bắt buộc phải sử dụng cấu trúc dữ liệu HashSet để lưu trữ trạng thái nhằm tối ưu hóa hiệu năng, giảm độ phức tạp thời gian từ O(N^2) xuống O(N).

[Định dạng] Trình bày nguyên nhân ngắn gọn và cung cấp đoạn mã Java hoàn chỉnh đã sửa bên trong một khối code (markdown).

3. Đoạn mã nguồn Java hoàn chỉnh do AI sinh ra (Sử dụng HashSet)
Nguyên nhân lỗi logic:
Lỗi nằm ở việc khởi tạo biến j trong vòng lặp thứ hai: int j = i;. Điều này khiến cho ở mỗi bước lặp, phần tử arr[i] sẽ tự so sánh với chính nó ở lần chạy đầu tiên của vòng lặp con. Vì arr[i] == arr[i] luôn trả về true, hàm sẽ lập tức kết thúc và trả về ngay phần tử đang xét (luôn là phần tử đầu tiên của mảng ở vị trí i=0). Cách sửa thông thường cho vòng lặp lồng nhau là int j = i + 1;.

Tuy nhiên, để tối ưu hiệu năng xuống O(N) như yêu cầu, dưới đây là phiên bản sử dụng HashSet:

Java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        // Sử dụng HashSet để theo dõi các phần tử đã duyệt qua
        Set<Integer> seen = new HashSet<>();
        
        for (int num : arr) {
            // Nếu phần tử đã tồn tại trong HashSet, đây chính là phần tử trùng lặp đầu tiên
            if (seen.contains(num)) {
                return num;
            }
            // Thêm phần tử vào HashSet để kiểm tra cho các bước lặp sau
            seen.add(num);
        }
        
        // Trả về null nếu duyệt hết mảng mà không tìm thấy phần tử trùng lặp nào
        return null;
    }
}
