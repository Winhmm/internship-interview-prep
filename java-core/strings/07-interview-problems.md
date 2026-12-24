# Bài 7: Bài toán về chuỗi khi phỏng vấn (String Interview Problems)

> **Java Core · String · Bài 7/7**
>
> Rất nhiều vòng phỏng vấn thực tập có ít nhất một bài về chuỗi, vì đề ngắn, ai cũng hiểu, mà nhìn cách làm là biết trình độ. Tin vui: đề thì hàng trăm, nhưng **chiêu** chỉ có vài. Bài này dạy bốn chiêu, mỗi chiêu vài đề kinh điển được giải từng bước, từ cách ngây thơ tới cách tốt. Cuối bài là quy tắc dùng `String` trong dự án thật và phần ôn lại cả bảy bài.

**Sau bài này bạn sẽ nắm được:**

- [x] Nhìn đề là đoán được nên dùng chiêu nào
- [x] Giải các đề kinh điển: palindrome, anagram, đảo từ, chuỗi con dài nhất không lặp
- [x] Nói được độ phức tạp của từng cách
- [x] Biết phải **hỏi lại** người phỏng vấn điều gì trước khi viết
- [x] Nắm mười câu hỏi lý thuyết về `String` hay gặp nhất

**Bản đồ bài học:**

```mermaid
mindmap
  root((Bài toán chuỗi))
    Trước khi viết
      Hỏi lại đề
      Ví dụ ở mép
    Bốn chiêu
      Đếm
      Hai con trỏ
      Cửa sổ trượt
      Đổi cách nhìn
    Đề kinh điển
      Palindrome
      Anagram
      Đảo từ
      Dài nhất không lặp
    Trong dự án
      Quy tắc dùng String
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Với mỗi đề, **tự làm 15 phút** trước khi đọc lời giải. Làm ra cách chậm cũng tốt: đó là điểm xuất phát.
> 2. Khi dạy, viết chuỗi lên bảng, dùng **hai ngón tay** chỉ vào hai vị trí và di chuyển. Hai con trỏ và cửa sổ trượt nhìn bằng tay thì hiểu ngay, nhìn bằng code thì không.
> 3. Khi phỏng vấn, **nói ra suy nghĩ**. Người ta chấm cách nghĩ nhiều hơn chấm đáp án.

> [!NOTE]
> **Kiến thức cần có trước:** sáu bài đầu của phần String, [HashMap](../collections/14-hash-map.md) và [HashSet](../collections/10-hash-set.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Trước khi viết dòng code đầu tiên](#1-trước-khi-viết-dòng-code-đầu-tiên)
2. [Chiêu 1: đếm](#2-chiêu-1-đếm)
3. [Chiêu 2: hai con trỏ](#3-chiêu-2-hai-con-trỏ)
4. [Chiêu 3: cửa sổ trượt](#4-chiêu-3-cửa-sổ-trượt)
5. [Chiêu 4: đổi cách nhìn](#5-chiêu-4-đổi-cách-nhìn)
6. [Quy tắc dùng String trong dự án thật](#6-quy-tắc-dùng-string-trong-dự-án-thật)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: "Có phải ý bạn là...?"](#8-ví-dụ-tổng-hợp-có-phải-ý-bạn-là)
9. [Ôn lại bảy bài và mười câu phỏng vấn](#9-ôn-lại-bảy-bài-và-mười-câu-phỏng-vấn)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Ông Sáu nghỉ hưu, mở **câu lạc bộ đố chữ** ở nhà văn hóa. Tuần nào ông cũng ra đề, và bọn trẻ mỗi đứa có một chiêu riêng:

- Đề: *"Chữ này đọc xuôi đọc ngược có giống nhau không?"* Bé **Na** đặt hai ngón tay ở hai đầu, tiến dần vào giữa. Gặp nhau mà chưa thấy khác thì là giống.
- Đề: *"Hai chữ này có phải cùng một bộ chữ cái đảo lại không?"* Bé **Tí** lấy giấy kẻ bảng, **đếm** từng chữ cái.
- Đề: *"Tìm đoạn dài nhất không có chữ nào lặp."* Bé **Bi** cắt một **khung giấy** co giãn được, đặt lên dòng chữ. Chưa lặp thì kéo mép phải ra, bị lặp thì co mép trái vào.
- Đề: *"Vòng tròn chữ này có xoay thành chữ kia được không?"* Bé **Su** không xoay gì cả. Bé viết chữ đó **hai lần liền nhau** rồi tìm chữ kia bên trong.

Ông Sáu bảo: *"Đề thì ông ra cả đời không hết. Nhưng chiêu thì chỉ có bốn đứa này thôi."*

![Bốn chiêu: hai ngón tay, bảng đếm, khung giấy co giãn, và viết hai lần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/07-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Palindrome** | Đọc xuôi đọc ngược như nhau | `level`, `noon` |
| **Anagram** | Cùng một bộ chữ cái, xếp khác thứ tự | `listen` và `silent` |
| **Hai con trỏ (two pointers)** | Hai vị trí cùng di chuyển trên chuỗi | Hai ngón tay của Na |
| **Cửa sổ trượt (sliding window)** | Một đoạn liền nhau, hai mép di chuyển | Khung giấy của Bi |
| **Chuỗi con (substring)** | Đoạn **liền nhau** | Cắt một khúc |
| **Dãy con (subsequence)** | Bỏ bớt chữ, giữ thứ tự, không cần liền | Nhặt vài hạt trên xâu chuỗi |
| **Trường hợp mép (edge case)** | Rỗng, một ký tự, tất cả giống nhau | Chỗ hay bị quên |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 3.1, 3.2 | Giải được các đề cơ bản |
| **Lần hai** | 2.2, 4, 5, 8 | Giải được đề mức trung bình |
| **Khi ôn phỏng vấn** | 6, 7, 9 | Ôn lại cả phần String |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Trước khi viết dòng code đầu tiên

Người phỏng vấn thường cố tình ra đề **thiếu**. Hỏi lại là được điểm:

| Câu nên hỏi | Vì sao quan trọng |
| :--- | :--- |
| Chuỗi có thể `null` hay rỗng không? | Trả về gì trong trường hợp đó? |
| Có phân biệt hoa thường không? | `Level` có phải palindrome không? |
| Có tính dấu cách, dấu câu không? | Đổi hẳn cách làm |
| Chỉ chữ tiếng Anh, hay mọi ký tự? | Dùng mảng 26 ô, hay phải dùng `HashMap` |
| Chuỗi dài cỡ nào? | Vài trăm thì O(n²) cũng được, một triệu thì phải O(n) |

Rồi đi theo bốn bước: **ví dụ nhỏ bằng tay, cách ngây thơ, cách tốt hơn, chạy thử với trường hợp mép**. Có cách ngây thơ chạy được vẫn hơn cách hay mà viết dở dang.

| Đề có những chữ này | Nghĩ tới chiêu |
| :--- | :--- |
| "đếm", "bao nhiêu lần", "cùng bộ chữ cái", "không lặp" | **Đếm** |
| "đối xứng", "đảo", "từ hai đầu" | **Hai con trỏ** |
| "đoạn **liền nhau** dài nhất, ngắn nhất thỏa..." | **Cửa sổ trượt** |
| "xoay", "phần đầu chung", "nhóm lại" | **Đổi cách nhìn** |

---

## 2. Chiêu 1: đếm

### 2.1. Anagram

*Hai chuỗi có cùng một bộ chữ cái không?* Ví dụ `listen` và `silent`.

```java
import java.util.Arrays;

public class Main {
    static boolean bySorting(String a, String b) {               // O(n log n)
        char[] x = a.toCharArray();
        char[] y = b.toCharArray();
        Arrays.sort(x);
        Arrays.sort(y);
        return Arrays.equals(x, y);
    }

    static boolean byCounting(String a, String b) {              // O(n)
        if (a.length() != b.length()) {
            return false;
        }
        int[] count = new int[26];
        for (int i = 0; i < a.length(); i++) {
            count[a.charAt(i) - 'a']++;                          // chuỗi a thì cộng
            count[b.charAt(i) - 'a']--;                          // chuỗi b thì trừ
        }
        for (int c : count) {
            if (c != 0) {
                return false;
            }
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println(bySorting("listen", "silent") + " " + byCounting("listen", "silent"));
        System.out.println(bySorting("aab", "abb") + " " + byCounting("aab", "abb"));
    }
}
```

**Kết quả:**

```text
true true
false false
```

Mảng 26 ô với `c - 'a'` ([bài 1](./01-string-basics.md)) là công cụ đếm nhanh nhất khi biết chắc chỉ có `a` tới `z`. Có thể gặp ký tự khác thì dùng `HashMap<Character, Integer>` với `merge`.

### 2.2. Ký tự đầu tiên không lặp

*Trong `"swiss"`, ký tự đầu tiên chỉ xuất hiện một lần là gì?*

```java
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.Optional;

public class Main {
    static Optional<Character> firstUnique(String s) {
        Map<Character, Integer> count = new LinkedHashMap<>();        // giữ thứ tự xuất hiện
        for (char c : s.toCharArray()) {
            count.merge(c, 1, Integer::sum);
        }
        return count.entrySet().stream()
                .filter(e -> e.getValue() == 1)
                .map(Map.Entry::getKey)
                .findFirst();
    }

    public static void main(String[] args) {
        System.out.println(firstUnique("swiss"));
        System.out.println(firstUnique("aabb"));
    }
}
```

**Kết quả:**

```text
Optional[w]
Optional.empty
```

Cách ngây thơ là với mỗi ký tự lại đi dò cả chuỗi: O(n²). Đếm trước một lượt rồi xem lại một lượt: O(n). **Đi hai lượt không phải là chậm**, 2n vẫn là O(n).

---

## 3. Chiêu 2: hai con trỏ

### 3.1. Palindrome

*Bỏ qua dấu câu và hoa thường, chuỗi có đọc xuôi ngược như nhau không?*

```java
public class Main {
    static boolean isPalindrome(String s) {
        int left = 0;
        int right = s.length() - 1;
        while (left < right) {
            if (!Character.isLetterOrDigit(s.charAt(left))) {
                left++;                                          // bỏ qua dấu câu bên trái
            } else if (!Character.isLetterOrDigit(s.charAt(right))) {
                right--;                                         // bỏ qua dấu câu bên phải
            } else if (Character.toLowerCase(s.charAt(left)) != Character.toLowerCase(s.charAt(right))) {
                return false;
            } else {
                left++;
                right--;
            }
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println(isPalindrome("level"));
        System.out.println(isPalindrome("A man, a plan, a canal: Panama"));
        System.out.println(isPalindrome("hello"));
        System.out.println(isPalindrome("") + " " + isPalindrome("x") + " " + isPalindrome(".,"));
    }
}
```

**Kết quả:**

```text
true
true
false
true true true
```

![Hai ngón tay từ hai đầu chữ level tiến vào giữa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/07-two-pointers.png)

Viết `s.equals(new StringBuilder(s).reverse().toString())` cũng đúng cho đề đơn giản, và nên nói ra. Nhưng cách hai con trỏ không tốn thêm bộ nhớ, và dừng ngay khi thấy khác.

### 3.2. Đảo thứ tự các từ

*`"  the sky  is blue "` thành `"blue is sky the"`.*

```java
public class Main {
    static String withSplit(String s) {
        String[] words = s.strip().split("\\s+");
        StringBuilder sb = new StringBuilder();
        for (int i = words.length - 1; i >= 0; i--) {
            sb.append(words[i]).append(i > 0 ? " " : "");
        }
        return sb.toString();
    }

    static String withPointers(String s) {                       // không dùng split
        StringBuilder sb = new StringBuilder();
        int end = s.length();
        while (end > 0) {
            if (s.charAt(end - 1) == ' ') {
                end--;
                continue;
            }
            int start = s.lastIndexOf(' ', end - 1) + 1;         // không thấy thì -1 + 1 = 0
            if (!sb.isEmpty()) {
                sb.append(' ');
            }
            sb.append(s, start, end);                            // chép một đoạn, khỏi tạo chuỗi con
            end = start;
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        String s = "  the sky  is blue ";
        System.out.println("[" + withSplit(s) + "]");
        System.out.println("[" + withPointers(s) + "]");
        System.out.println("[" + withSplit("   ") + "] [" + withPointers("   ") + "]");
    }
}
```

**Kết quả:**

```text
[blue is sky the]
[blue is sky the]
[] []
```

Đưa ra cách `split` trước, vì nó ngắn và rõ. Người phỏng vấn hỏi "không dùng split thì sao?" thì mới tới cách sau.

---

## 4. Chiêu 3: cửa sổ trượt

*Độ dài đoạn liền nhau **dài nhất** không có ký tự lặp.* Với `"abcabcbb"` là 3 (`abc`). Đây là đề [LeetCode số 3](https://leetcode.com/problems/longest-substring-without-repeating-characters/), một trong những đề hay gặp nhất.

Cách ngây thơ: thử mọi đoạn, O(n²) hoặc O(n³). Cách của bé Bi: một khung co giãn.

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    static int longest(String s) {
        Map<Character, Integer> lastSeen = new HashMap<>();      // ký tự, và vị trí thấy gần nhất
        int best = 0;
        int left = 0;
        for (int right = 0; right < s.length(); right++) {       // mép phải luôn tiến
            char c = s.charAt(right);
            Integer seen = lastSeen.get(c);
            if (seen != null && seen >= left) {                  // c đã có trong khung
                left = seen + 1;                                 // mép trái nhảy qua chỗ lặp
            }
            lastSeen.put(c, right);
            best = Math.max(best, right - left + 1);
        }
        return best;
    }

    public static void main(String[] args) {
        for (String s : new String[]{"abcabcbb", "bbbbb", "pwwkew", "abba", ""}) {
            System.out.println("[" + s + "] " + longest(s));
        }
    }
}
```

**Kết quả:**

```text
[abcabcbb] 3
[bbbbb] 1
[pwwkew] 3
[abba] 2
[] 0
```

![Khung trượt trên abcabcbb: mép phải tiến, gặp chữ lặp thì mép trái nhảy tới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/07-window.png)

Mỗi mép chỉ đi **tới**, không bao giờ lùi, nên tổng cộng O(n).

Điều kiện `seen >= left` là chỗ hầu hết mọi người viết thiếu. Với `"abba"`: tới chữ `a` cuối, `a` từng thấy ở vị trí 0, nhưng vị trí đó đã nằm **ngoài** khung. Không kiểm tra thì mép trái bị kéo **lùi** về 1, và ra đáp án sai là 3.

---

## 5. Chiêu 4: đổi cách nhìn

### 5.1. Xoay chuỗi

*`"cdeab"` có phải là `"abcde"` xoay đi không?* Viết chuỗi hai lần liền nhau, mọi cách xoay đều nằm trong đó:

```java
public class Main {
    static boolean isRotation(String a, String b) {
        return a.length() == b.length() && (a + a).contains(b);
    }

    public static void main(String[] args) {
        System.out.println(isRotation("abcde", "cdeab"));        // abcdeabcde có chứa cdeab
        System.out.println(isRotation("abcde", "abced"));
        System.out.println(isRotation("abc", "ab"));
    }
}
```

**Kết quả:**

```text
true
false
false
```

Vì sao đúng? Xoay nghĩa là cắt chuỗi làm hai khúc rồi đổi chỗ: `ab` + `cde` thành `cde` + `ab`. Viết `abcde` hai lần thì ở giữa luôn có sẵn khúc sau nối liền với khúc trước. Dòng kết quả cuối nhắc bạn phải so độ dài: `abcabc` có chứa `ab`, nhưng `ab` không phải là `abc` xoay đi.

### 5.2. Nhóm các anagram

*Gom `[eat, tea, tan, ate, nat, bat]` thành từng nhóm.* So từng cặp thì chậm. Hãy tìm một **"chữ ký"** mà các anagram đều giống nhau: chính là chữ đã sắp xếp.

```java
import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

public class Main {
    static String signature(String word) {
        char[] letters = word.toCharArray();
        Arrays.sort(letters);
        return new String(letters);                              // eat, tea, ate đều thành aet
    }

    public static void main(String[] args) {
        Map<String, List<String>> groups = List.of("eat", "tea", "tan", "ate", "nat", "bat").stream()
                .collect(Collectors.groupingBy(Main::signature, TreeMap::new, Collectors.toList()));
        System.out.println(groups);
    }
}
```

**Kết quả:**

```text
{abt=[bat], aet=[eat, tea, ate], ant=[tan, nat]}
```

Ý tưởng "đổi mỗi thứ thành một khóa chung rồi gom bằng `Map`" dùng được cho rất nhiều đề.

### 5.3. Phần đầu chung dài nhất

*`[flower, flow, flight]` ra `fl`.* Sắp xếp xong thì chỉ cần so **chuỗi đầu và chuỗi cuối**: mọi chuỗi ở giữa đều nằm giữa hai chuỗi đó.

```java
import java.util.Arrays;

public class Main {
    static String commonPrefix(String... words) {
        if (words.length == 0) {
            return "";
        }
        String[] sorted = words.clone();                         // không sửa mảng của người gọi
        Arrays.sort(sorted);
        String first = sorted[0];
        String last = sorted[sorted.length - 1];
        int i = 0;
        while (i < first.length() && i < last.length() && first.charAt(i) == last.charAt(i)) {
            i++;
        }
        return first.substring(0, i);
    }

    public static void main(String[] args) {
        System.out.println("[" + commonPrefix("flower", "flow", "flight") + "]");
        System.out.println("[" + commonPrefix("dog", "car") + "] [" + commonPrefix("same") + "]");
    }
}
```

**Kết quả:**

```text
[fl]
[] [same]
```

Sau khi sắp xếp thì được `flight`, `flow`, `flower`. So `flight` với `flower` được `fl`, và `flow` nằm giữa hai từ đó nên chắc chắn cũng bắt đầu bằng `fl`. Dòng thứ hai thử hai trường hợp biên: không có gì chung thì ra chuỗi rỗng, chỉ có một từ thì ra chính nó.

Cách khác không cần sắp xếp: lấy từ đầu tiên làm chuẩn, rồi cắt ngắn dần cho tới khi mọi từ đều `startsWith` nó. Cách đó còn nhanh hơn một chút, nhưng cách sắp xếp thì dễ nhớ hơn khi phỏng vấn.

---

## 6. Quy tắc dùng String trong dự án thật

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Quy tắc | Vì sao |
| :--- | :--- |
| Làm sạch dữ liệu **ngay ở cửa vào**: `strip`, NFC, kiểm tra rỗng | Phía trong khỏi phải lo |
| Tập giá trị cố định thì dùng **`enum`**, đừng dùng chuỗi | `"PENDING"` gõ nhầm thành `"PENDNG"` thì trình biên dịch không biết |
| Mỗi loại dữ liệu một kiểu riêng: `record Email(String value)` | Không truyền nhầm tên vào chỗ email |
| Câu lệnh SQL: dùng tham số `?`, **không bao giờ** ghép chuỗi | Ghép là mở cửa cho SQL injection |
| Không ghi mật khẩu, token, số thẻ ra log | Log ai cũng đọc được |
| Chuỗi lặp lại nhiều nơi thì đặt hằng số | Sửa một chỗ |
| Trả về `""` hay `Optional`, đừng trả về `null` | Người gọi hay quên kiểm tra |
| Xử lý chữ cho máy thì `Locale.ROOT` và UTF-8 | Chạy máy nào cũng giống nhau |

Ví dụ cho quy tắc thứ ba, một lần kiểm tra dùng mãi mãi:

```java
import java.util.Locale;

record Email(String value) {
    Email {
        if (value == null || value.isBlank()) {
            throw new IllegalArgumentException("email is required");
        }
        value = value.strip().toLowerCase(Locale.ROOT);
        int at = value.indexOf('@');
        if (at <= 0 || at == value.length() - 1) {
            throw new IllegalArgumentException("bad email: " + value);
        }
    }

    String domain() {
        return value.substring(value.indexOf('@') + 1);
    }
}

public class Main {
    public static void main(String[] args) {
        Email a = new Email("  Mai@Shop.VN ");
        System.out.println(a.value() + " " + a.domain() + " " + a.equals(new Email("mai@shop.vn")));
        try {
            new Email("mai.shop.vn");
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
mai@shop.vn shop.vn true
bad email: mai.shop.vn
```

Phương thức nào nhận tham số kiểu `Email` thì chắc chắn nhận được email đã sạch, không cần kiểm tra lại.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Ôn cả bảy bài trong sáu dòng

```java
public class Main {
    public static void main(String[] args) {
        String s = "Java";
        s.concat("!");
        System.out.println(s + s.length());                      // bài 1
        System.out.println(s == "Ja" + "va");                    // bài 2
        System.out.println(new StringBuilder(s).reverse().append(1 + 1));     // bài 3
        System.out.println("a,,b,,".split(",").length);          // bài 4
        System.out.println("a1b2".replaceAll("[a-z]", ""));      // bài 5
        System.out.println("Đà".length());                       // bài 6
    }
}
```

**Kết quả:**

```text
Java4
true
avaJ2
3
12
2
```

Sai câu nào thì quay lại đúng bài đó.

### 7.2. Độ phức tạp ẩn

```java
public class Main {
    static int steps = 0;

    static boolean unique(String s) {
        for (int i = 0; i < s.length(); i++) {
            steps += s.length() - i - 1;                         // số ký tự mà indexOf có thể phải xem
            if (s.indexOf(s.charAt(i), i + 1) != -1) {
                return false;
            }
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println(unique("abcdefghij") + " " + steps);
    }
}
```

**Kết quả:**

```text
true 45
```

Chỉ thấy **một** vòng `for`, nhưng đây là O(n²): `indexOf` bên trong cũng là một vòng lặp. `contains`, `substring`, `replace` cũng vậy. Mười ký tự mà 45 bước.

### 7.3. Trường hợp mép

```java
public class Main {
    static int countWords(String s) {
        return s.split(" ").length;
    }

    public static void main(String[] args) {
        System.out.println(countWords("one two") + " " + countWords("one  two") + " " + countWords(""));
    }
}
```

**Kết quả:**

```text
2 3 1
```

Chuỗi rỗng mà đếm ra **1** từ, hai dấu cách mà đếm ra **3** từ. Đúng phải là: `s.isBlank() ? 0 : s.strip().split("\\s+").length`.

---

## 8. Ví dụ tổng hợp: "Có phải ý bạn là...?"

Người dùng gõ `keybord`, trang web gợi ý `keyboard`. Để biết hai chữ giống nhau cỡ nào, ta đếm **số lần sửa ít nhất** (thêm, xóa, hay đổi một chữ) để biến chữ này thành chữ kia. Con số đó tên là **khoảng cách Levenshtein**.

```java
import java.util.Comparator;
import java.util.List;
import java.util.Locale;

class Suggester {
    private final List<String> words;

    Suggester(List<String> words) {
        this.words = List.copyOf(words);
    }

    static int distance(String a, String b) {
        int[] previous = new int[b.length() + 1];
        for (int j = 0; j <= b.length(); j++) {
            previous[j] = j;                                             // từ chuỗi rỗng: phải thêm j chữ
        }
        for (int i = 1; i <= a.length(); i++) {
            int[] current = new int[b.length() + 1];
            current[0] = i;                                              // thành chuỗi rỗng: phải xóa i chữ
            for (int j = 1; j <= b.length(); j++) {
                int change = previous[j - 1] + (a.charAt(i - 1) == b.charAt(j - 1) ? 0 : 1);
                int remove = previous[j] + 1;
                int add = current[j - 1] + 1;
                current[j] = Math.min(change, Math.min(remove, add));
            }
            previous = current;
        }
        return previous[b.length()];
    }

    List<String> suggest(String typed) {
        String key = typed.strip().toLowerCase(Locale.ROOT);
        int allowed = Math.max(1, key.length() / 3);                     // chữ dài thì cho sai nhiều hơn
        record Candidate(String word, int distance) { }
        return words.stream()
                .map(w -> new Candidate(w, distance(key, w)))
                .filter(c -> c.distance() <= allowed)
                .sorted(Comparator.comparingInt(Candidate::distance).thenComparing(Candidate::word))
                .limit(3)
                .map(Candidate::word)
                .toList();
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Suggester.distance("cat", "cart") + " " + Suggester.distance("cat", "cut")
                + " " + Suggester.distance("kitten", "sitting"));
        Suggester s = new Suggester(List.of("keyboard", "key", "monitor", "mouse", "house", "motor"));
        for (String typed : new String[]{"keybord", "mouce", "Monitr", "xyz"}) {
            System.out.println(typed + " -> " + s.suggest(typed));
        }
    }
}
```

**Kết quả:**

```text
1 1 3
keybord -> [keyboard]
mouce -> [mouse]
Monitr -> [monitor]
xyz -> []
```

![Bảng tính khoảng cách từ cat tới cart, ô góc dưới bên phải là đáp án](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/strings/07-edit-distance.png)

Mỗi ô của bảng trả lời một câu hỏi nhỏ: "biến `i` chữ đầu của `a` thành `j` chữ đầu của `b` mất mấy lần sửa?". Ô mới chỉ cần nhìn ba ô bên cạnh. Kỹ thuật này gọi là **quy hoạch động**. Vì mỗi hàng chỉ cần hàng ngay trên nó, ta giữ hai hàng thay vì cả bảng.

---

## 9. Ôn lại bảy bài và mười câu phỏng vấn

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che cột giữa, tự trả lời thành tiếng rồi mới xem.

| # | Câu hỏi | Ý chính | Bài |
| :---: | :--- | :--- | :---: |
| 1 | Vì sao `String` bất biến? | Dùng chung trong Pool, bảo mật, an toàn nhiều luồng, làm khóa `HashMap` | [1](./01-string-basics.md) |
| 2 | `==` và `equals`? | Cùng đối tượng, và cùng nội dung | [2](./02-string-comparison-and-pool.md) |
| 3 | String Pool là gì, nằm ở đâu? | Kho dùng chung cho literal, trên heap | [2](./02-string-comparison-and-pool.md) |
| 4 | `new String("abc")` tạo mấy đối tượng? | Một hoặc hai | [2](./02-string-comparison-and-pool.md) |
| 5 | `String`, `StringBuilder`, `StringBuffer`? | Không sửa được, sửa được, sửa được và có khóa | [3](./03-string-builder.md) |
| 6 | Vì sao `+` trong vòng lặp chậm? | Mỗi lần chép lại toàn bộ, O(n²) | [3](./03-string-builder.md) |
| 7 | `"a,b,,".split(",")` ra mấy phần? | Hai. Muốn giữ hết thì thêm `-1` | [4](./04-formatting-and-parsing.md) |
| 8 | `matches` và `find`? | Cả chuỗi, và một chỗ bất kỳ | [5](./05-regular-expressions.md) |
| 9 | Java dùng bảng mã nào? | Bên trong UTF-16, đọc ghi mặc định UTF-8 từ Java 18 | [6](./06-unicode-and-encoding.md) |
| 10 | Kiểm tra palindrome thế nào? | Hai con trỏ, O(n), không tốn thêm bộ nhớ | [7](#31-palindrome) |

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Viết code ngay khi vừa nghe đề | Giải nhầm đề. Hỏi lại trước |
| 2 | Quên chuỗi rỗng và chuỗi một ký tự | Lỗi vượt mép, hoặc đáp án sai |
| 3 | Dùng mảng 26 ô khi có chữ hoa, số, tiếng Việt | `ArrayIndexOutOfBoundsException` |
| 4 | `indexOf`, `contains` trong vòng lặp mà tưởng là O(n) | Thật ra là O(n²) |
| 5 | Ghép đáp án bằng `+=` | O(n²). Dùng `StringBuilder` |
| 6 | Cửa sổ trượt thiếu điều kiện `seen >= left` | Mép trái chạy lùi, sai với `"abba"` |
| 7 | Nhầm chuỗi con (liền nhau) với dãy con (không cần liền) | Hai bài toán khác hẳn |
| 8 | So sánh `Integer` lấy từ `Map` bằng `==` | Đúng với số nhỏ, sai với số lớn hơn 127. Dùng `equals` |
| 9 | Im lặng suốt lúc giải | Người phỏng vấn không biết bạn nghĩ gì để giúp |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Hỏi lại đề: `null`, rỗng, hoa thường, dấu câu, loại ký tự, độ dài.
> - Bốn chiêu: **đếm**, **hai con trỏ**, **cửa sổ trượt**, **đổi cách nhìn**.
> - Chỉ có `a` tới `z` thì đếm bằng `int[26]`, còn lại dùng `HashMap`.
> - Hai con trỏ cho đề đối xứng, cửa sổ trượt cho **đoạn liền nhau** dài nhất hay ngắn nhất.
> - `indexOf`, `contains`, `substring` đều có vòng lặp bên trong.
> - Trong dự án: làm sạch ở cửa vào, `enum` cho tập cố định, `record` cho dữ liệu có nghĩa, không ghép SQL.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Dãy con

Viết `isSubsequence(String small, String big)`: `small` có phải là `big` sau khi bỏ bớt vài chữ (giữ nguyên thứ tự) không? Ví dụ `"ace"` nằm trong `"abcde"`, còn `"aec"` thì không.

**Kết quả cần in ra:**

```text
true false true false
```

<details>
<summary><b>Gợi ý</b></summary>

Hai con trỏ, mỗi con một chuỗi. Con trỏ trên `big` luôn tiến, con trỏ trên `small` chỉ tiến khi khớp.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static boolean isSubsequence(String small, String big) {
        int i = 0;
        for (int j = 0; j < big.length() && i < small.length(); j++) {
            if (small.charAt(i) == big.charAt(j)) {
                i++;
            }
        }
        return i == small.length();
    }

    public static void main(String[] args) {
        System.out.println(isSubsequence("ace", "abcde") + " " + isSubsequence("aec", "abcde")
                + " " + isSubsequence("", "abc") + " " + isSubsequence("a", ""));
    }
}
```

</details>

### 12.2. Vừa: Chuỗi thành số

Tự viết `parse(String s)` như `Integer.parseInt`, không dùng hàm có sẵn: cho phép dấu `+` hoặc `-` ở đầu, có ký tự lạ thì ném `NumberFormatException`, vượt quá `int` cũng ném.

**Kết quả cần in ra:**

```text
42 -7 15 -2147483648
empty
no digits: -
bad character 'a' in 1a
too big: 2147483648
too big: 99999999999999999999999
```

<details>
<summary><b>Gợi ý</b></summary>

`result = result * 10 + (c - '0')`. Dùng `long` để chứa, và kiểm tra tràn sau **mỗi** chữ số. Nhớ `-2147483648` là hợp lệ, còn `2147483648` thì không.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static int parse(String s) {
        if (s == null || s.isEmpty()) {
            throw new NumberFormatException("empty");
        }
        boolean negative = s.charAt(0) == '-';
        int start = negative || s.charAt(0) == '+' ? 1 : 0;
        if (start == s.length()) {
            throw new NumberFormatException("no digits: " + s);
        }
        long result = 0;
        for (int i = start; i < s.length(); i++) {
            char c = s.charAt(i);
            if (c < '0' || c > '9') {
                throw new NumberFormatException("bad character '" + c + "' in " + s);
            }
            result = result * 10 + (c - '0');
            if (result > Integer.MAX_VALUE + (negative ? 1L : 0L)) {
                throw new NumberFormatException("too big: " + s);
            }
        }
        return (int) (negative ? -result : result);
    }

    public static void main(String[] args) {
        System.out.println(parse("42") + " " + parse("-7") + " " + parse("+0015") + " " + parse("-2147483648"));
        for (String bad : new String[]{"", "-", "1a", "2147483648", "99999999999999999999999"}) {
            try {
                System.out.println(parse(bad));
            } catch (NumberFormatException e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

Kiểm tra sau từng chữ số nên biến `long` không bao giờ kịp tràn, dù chuỗi dài bao nhiêu.

</details>

### 12.3. Khó: Khung nhỏ nhất

Cho `text` và `need`. Tìm đoạn liền nhau **ngắn nhất** của `text` chứa đủ mọi ký tự của `need`, tính cả số lần. Không có thì trả về chuỗi rỗng. Yêu cầu O(n). (LeetCode số 76, mức khó.)

**Kết quả cần in ra:**

```text
[BANC]
[abb]
[]
```

<details>
<summary><b>Gợi ý</b></summary>

Cửa sổ trượt: mép phải tiến cho tới khi khung **đủ**, rồi co mép trái lại hết mức trong khi **vẫn đủ**, ghi nhận, rồi tiến tiếp. Giữ một mảng `missing[c]` và một số `lacking` là tổng số ký tự còn thiếu, để biết "đủ chưa" trong O(1).

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static String smallestWindow(String text, String need) {
        if (need.isEmpty() || text.length() < need.length()) {
            return "";
        }
        int[] missing = new int[128];                            // dương: còn thiếu, âm: đang thừa
        for (char c : need.toCharArray()) {
            missing[c]++;
        }
        int lacking = need.length();
        int bestStart = 0;
        int bestLength = Integer.MAX_VALUE;
        int left = 0;
        for (int right = 0; right < text.length(); right++) {
            if (missing[text.charAt(right)]-- > 0) {
                lacking--;                                       // ký tự này thật sự đang cần
            }
            while (lacking == 0) {                               // khung đang đủ: thử co lại
                if (right - left + 1 < bestLength) {
                    bestLength = right - left + 1;
                    bestStart = left;
                }
                if (++missing[text.charAt(left)] > 0) {
                    lacking++;                                   // vừa đánh rơi một ký tự cần thiết
                }
                left++;
            }
        }
        return bestLength == Integer.MAX_VALUE ? "" : text.substring(bestStart, bestStart + bestLength);
    }

    public static void main(String[] args) {
        System.out.println("[" + smallestWindow("ADOBECODEBANC", "ABC") + "]");
        System.out.println("[" + smallestWindow("aabbcc", "abb") + "]");
        System.out.println("[" + smallestWindow("a", "aa") + "]");
    }
}
```

Có `while` bên trong `for` nhưng vẫn O(n), vì `left` chỉ tiến, tổng cộng không quá n bước. Mảng 128 ô chỉ dùng được cho ký tự ASCII. Có tiếng Việt thì đổi sang `HashMap`.

</details>

---

## 13. Câu hỏi ôn tập

### Trước khi viết

<details>
<summary><b>Câu 1:</b> Nghe đề về chuỗi, nên hỏi lại những gì?</summary>

Có `null` hay rỗng không, có phân biệt hoa thường không, có tính dấu câu không, gồm những ký tự nào, dài cỡ nào.

</details>

<details>
<summary><b>Câu 2:</b> Kể bốn chiêu hay dùng.</summary>

Đếm, hai con trỏ, cửa sổ trượt, đổi cách nhìn. Đếm cho bài về số lần xuất hiện, hai con trỏ cho bài so hai đầu, cửa sổ trượt cho bài đoạn liền nhau, đổi cách nhìn cho bài xoay chuỗi hay nhóm anagram.

</details>

<details>
<summary><b>Câu 3:</b> Đề nói "đoạn liền nhau dài nhất thỏa điều kiện" thì nghĩ tới gì?</summary>

Cửa sổ trượt. Mép phải mở rộng để thêm ký tự, mép trái thu lại khi điều kiện bị phá. Mỗi ký tự vào và ra khung nhiều nhất một lần.

</details>

<details>
<summary><b>Câu 4:</b> Chuỗi con và dãy con khác nhau thế nào?</summary>

Chuỗi con phải liền nhau. Dãy con chỉ cần giữ thứ tự. Với `abcde`: `bcd` là chuỗi con, còn `ace` là dãy con nhưng không phải chuỗi con. Đọc nhầm hai chữ này là giải sai đề.

</details>

<details>
<summary><b>Câu 5:</b> Có nên nói ra cách ngây thơ trước không?</summary>

Nên. Nó cho thấy bạn hiểu đề, rồi từ đó cải tiến. Nói kèm độ phức tạp: "cách này O(n²), để em thử tìm cách tốt hơn". Im lặng nghĩ mười phút mới là điều đáng ngại.

</details>

### Đếm

<details>
<summary><b>Câu 6:</b> Anagram là gì?</summary>

Hai chuỗi có cùng bộ ký tự với cùng số lần, khác thứ tự. Ví dụ `listen` và `silent`. Khác độ dài thì chắc chắn không phải, nên kiểm tra độ dài đầu tiên.

</details>

<details>
<summary><b>Câu 7:</b> Kiểm tra anagram bằng những cách nào?</summary>

Sắp xếp rồi so sánh, O(n log n), hoặc đếm từng ký tự, O(n). Cách đếm: cộng 1 cho mỗi ký tự của chuỗi đầu, trừ 1 cho chuỗi sau, cuối cùng mọi ô đều phải bằng 0.

</details>

<details>
<summary><b>Câu 8:</b> Khi nào dùng <code>int[26]</code>, khi nào dùng <code>HashMap</code>?</summary>

Chắc chắn chỉ có `a` tới `z` thì dùng mảng, còn lại dùng `HashMap`.

</details>

<details>
<summary><b>Câu 9:</b> Tìm ký tự đầu tiên không lặp trong O(n) thế nào?</summary>

Đếm một lượt, rồi đi lại một lượt tìm ký tự có số đếm bằng 1.

</details>

<details>
<summary><b>Câu 10:</b> Đi qua chuỗi hai lượt thì độ phức tạp là gì?</summary>

Vẫn là O(n). 2n bước vẫn tăng thẳng theo n, mà ký hiệu O bỏ qua hằng số. Chỉ khi lồng hai vòng vào nhau mới thành O(n²).

</details>

<details>
<summary><b>Câu 11:</b> Vì sao dùng <code>LinkedHashMap</code> ở bài ký tự đầu tiên không lặp?</summary>

Nó giữ thứ tự xuất hiện của các ký tự. Khi đếm xong chỉ cần tìm mục đầu tiên có giá trị 1. `HashMap` xếp theo mã băm nên "mục đầu tiên" không có ý nghĩa gì.

</details>

### Hai con trỏ

<details>
<summary><b>Câu 12:</b> Kiểm tra palindrome bằng hai con trỏ thế nào?</summary>

Một con ở đầu, một con ở cuối, so từng cặp và tiến vào giữa.

</details>

<details>
<summary><b>Câu 13:</b> Hơn cách đảo chuỗi rồi <code>equals</code> ở điểm nào?</summary>

Không cần tạo chuỗi mới và dừng ngay khi thấy khác. Bộ nhớ thêm là O(1) thay vì O(n). Với chuỗi `"xa....a"` thì so một cặp là biết ngay kết quả.

</details>

<details>
<summary><b>Câu 14:</b> Chuỗi rỗng có phải palindrome không?</summary>

Theo quy ước thường gặp là có, nhưng nên hỏi lại. Hỏi lại câu này cũng là cách cho người phỏng vấn thấy bạn để ý tới trường hợp biên.

</details>

<details>
<summary><b>Câu 15:</b> Đảo thứ tự các từ trong câu bằng cách ngắn nhất?</summary>

`strip().split("\\s+")` rồi ghép ngược bằng `StringBuilder`.

</details>

### Cửa sổ trượt

<details>
<summary><b>Câu 16:</b> Vì sao cửa sổ trượt là O(n) dù có thể có hai vòng lặp?</summary>

Mỗi mép chỉ đi tới, tổng số bước không quá 2n. Vòng trong không chạy lại từ đầu mỗi lần. Tính cho cả chương trình, mép trái đi nhiều nhất n bước, mép phải cũng n bước.

</details>

<details>
<summary><b>Câu 17:</b> Đoạn dài nhất không lặp của <code>"abcabcbb"</code> dài mấy?</summary>

3, là `abc`. Gặp `a` lần thứ hai thì mép trái nhảy qua chữ `a` cũ, khung trượt tiếp nhưng không bao giờ dài hơn 3.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao cần điều kiện <code>seen &gt;= left</code>?</summary>

Để bỏ qua những lần xuất hiện đã nằm ngoài khung, nếu không mép trái sẽ chạy lùi.

</details>

<details>
<summary><b>Câu 19:</b> Chuỗi nào hay được dùng để thử lỗi đó?</summary>

`"abba"`. Tới chữ `a` cuối, vị trí cũ của nó là 0, nằm ngoài khung. Quên điều kiện thì mép trái lùi về 1 và đáp án sai thành 3, đúng ra là 2.

</details>

### Đổi cách nhìn

<details>
<summary><b>Câu 20:</b> Kiểm tra <code>b</code> có phải là <code>a</code> xoay đi không thế nào?</summary>

Cùng độ dài và `(a + a).contains(b)`. Ví dụ `abcde` và `cdeab`: `abcdeabcde` có chứa `cdeab`. Quên kiểm tra độ dài thì `cde` cũng bị nhận nhầm.

</details>

<details>
<summary><b>Câu 21:</b> Gom nhóm các anagram bằng cách nào?</summary>

Dùng chữ đã sắp xếp làm khóa của `Map`. `eat`, `tea`, `ate` xếp chữ lại đều thành `aet`, nên rơi vào cùng một nhóm. Viết gọn bằng `computeIfAbsent(key, k -> new ArrayList<>()).add(word)`.

</details>

<details>
<summary><b>Câu 22:</b> Tìm phần đầu chung dài nhất của nhiều chuỗi bằng cách sắp xếp thế nào?</summary>

Sắp xếp rồi chỉ so chuỗi đầu với chuỗi cuối. Sau khi xếp, hai chuỗi khác nhau nhiều nhất nằm ở hai đầu. Phần đầu mà hai chuỗi đó cùng có thì mọi chuỗi ở giữa cũng có.

</details>

<details>
<summary><b>Câu 23:</b> Khoảng cách Levenshtein là gì?</summary>

Số lần thêm, xóa, đổi ký tự ít nhất để biến chuỗi này thành chuỗi kia.

</details>

### Độ phức tạp

<details>
<summary><b>Câu 24:</b> Gọi <code>indexOf</code> trong vòng lặp thì độ phức tạp là bao nhiêu?</summary>

O(n²), vì `indexOf` cũng phải đi qua chuỗi. Đây là vòng lặp ẩn: nhìn code chỉ thấy một `for`, nhưng `indexOf`, `contains`, `substring` bên trong đều phải đi từng ký tự.

</details>

<details>
<summary><b>Câu 25:</b> Ghép kết quả bằng <code>+=</code> trong vòng lặp có sao không?</summary>

Thành O(n²). Dùng `StringBuilder`. Người phỏng vấn hay để ý chỗ này, vì nó cho biết bạn có hiểu chuỗi bất biến không.

</details>

<details>
<summary><b>Câu 26:</b> Đếm từ bằng <code>s.split(" ").length</code> sai với những chuỗi nào?</summary>

Chuỗi rỗng và chuỗi có nhiều dấu cách liền nhau. `"".split(" ").length` ra 1 dù không có từ nào, `"a  b"` ra 3 vì có một ô trống ở giữa. Nên `strip()`, kiểm tra rỗng, rồi tách bằng `\\s+`.

</details>

### Trong dự án

<details>
<summary><b>Câu 27:</b> Vì sao nên dùng <code>enum</code> thay cho chuỗi khi giá trị cố định?</summary>

Gõ sai là trình biên dịch báo ngay, chuỗi thì không. `status.equals("PIAD")` vẫn biên dịch và âm thầm ra `false`. `Status.PIAD` thì lỗi ngay khi gõ, IDE còn gợi ý sẵn các giá trị đúng.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao không ghép chuỗi để tạo câu lệnh SQL?</summary>

Dễ bị SQL injection. Dùng tham số `?`. Người dùng nhập `' OR '1'='1` là đổi được ý nghĩa của câu lệnh. Với tham số, giá trị luôn chỉ là dữ liệu.

</details>

<details>
<summary><b>Câu 29:</b> <code>record Email(String value)</code> có lợi gì hơn một <code>String</code>?</summary>

Kiểm tra và làm sạch một lần khi tạo, không truyền nhầm sang loại dữ liệu khác.

</details>

<details>
<summary><b>Câu 30:</b> Nên làm sạch chuỗi đầu vào ở đâu?</summary>

Ngay khi nhận vào, trước khi xử lý và lưu. Bỏ khoảng trắng hai đầu, chuẩn hóa NFC, đổi chữ thường nếu cần (ví dụ email). Làm rải rác nhiều nơi thì chắc chắn sẽ sót một nơi.

</details>

---

| [« Bài 6: Unicode và tiếng Việt](./06-unicode-and-encoding.md) | [Về đầu trang](#bài-7-bài-toán-về-chuỗi-khi-phỏng-vấn-string-interview-problems) | [Về lộ trình String »](./01-string-basics.md#9-lộ-trình-7-bài-về-string) |
| :--- | :---: | ---: |
