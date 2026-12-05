# n8n i18n

[English](../README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [日本語](README.ja.md) | **Tiếng Việt** | [한국어](README.ko.md) | [ไทย](README.th.md)

Image container của [n8n](https://github.com/n8n-io/n8n) có giao diện trình soạn thảo hỗ trợ thêm 12 ngôn ngữ. Mỗi image được build từ mã nguồn của một bản phát hành ổn định chính thức của n8n, vì vậy nó chạy giống hệt image chính thức cùng phiên bản.

> [!NOTE]
> Đây là một dự án cộng đồng không chính thức. Dự án không liên kết với n8n GmbH và không được n8n GmbH xác nhận. Toàn bộ bản dịch giao diện được tạo bằng dịch máy với một mô hình ngôn ngữ lớn và chưa được người bản ngữ rà soát, nên một số cách diễn đạt có thể chưa chính xác. Các bản dịch của README này cũng do máy tạo; nếu có khác biệt, phiên bản tiếng Anh được ưu tiên.

## Ngôn ngữ được hỗ trợ

| Ngôn ngữ | Mã |
| --- | --- |
| 简体中文 | `zh-CN` |
| 繁體中文 | `zh-TW` |
| Español | `es` |
| العربية | `ar` |
| Français | `fr` |
| Português | `pt` |
| Русский | `ru` |
| Deutsch | `de` |
| 日本語 | `ja` |
| Tiếng Việt | `vi` |
| 한국어 | `ko` |
| ไทย | `th` |

> [!NOTE]
> Các ngôn ngữ được sắp xếp theo tổng số người nói trên thế giới (bản ngữ và ngôn ngữ thứ hai) từ nhiều đến ít, theo [Ethnologue](https://www.ethnologue.com/). Các liên kết ngôn ngữ ở đầu trang này cũng theo cùng thứ tự.

Tiếng Anh (`en`) được tích hợp sẵn trong n8n và vẫn là ngôn ngữ mặc định.

## Sử dụng image

Khởi động n8n với mã ngôn ngữ trong `N8N_DEFAULT_LOCALE`:

```bash
docker volume create n8n_data

docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e N8N_DEFAULT_LOCALE=vi \
  -v n8n_data:/home/node/.n8n \
  ghcr.io/malonzhao/n8n-i18n:latest
```

Sau đó mở <http://localhost:5678>. Với Docker Compose, hãy đặt cùng image và biến:

```yaml
services:
  n8n:
    image: ghcr.io/malonzhao/n8n-i18n:latest
    environment:
      - N8N_DEFAULT_LOCALE=vi
```

- Nếu không đặt `N8N_DEFAULT_LOCALE`, hoặc đặt một mã không có trong bảng trên, trình soạn thảo sẽ hiển thị bằng tiếng Anh.
- Cổng, người dùng, entrypoint và thư mục dữ liệu giống với image chính thức. Để chuyển một triển khai hiện có, hãy thay tên image chính thức bằng `ghcr.io/malonzhao/n8n-i18n` và giữ nguyên mọi thiết lập khác. Không phải phiên bản upstream nào cũng được xuất bản tại đây, vì vậy hãy chọn một tag phiên bản có trong trang [Releases](https://github.com/malonzhao/n8n-i18n/releases).
- Bản dịch bao phủ giao diện trình soạn thảo. Văn bản đến từ định nghĩa node, chẳng hạn mô tả node và tham số, vẫn giữ tiếng Anh.

## Tag của image

| Tag | Ý nghĩa |
| --- | --- |
| `X.Y.Z` | Bản phát hành `n8n@X.Y.Z` của n8n. Tag là phiên bản upstream đã bỏ tiền tố `n8n@`. |
| `latest` | Bản phát hành ổn định mới nhất của upstream mà kho này đã xuất bản. |

- Mỗi tag cung cấp image cho `linux/amd64` và `linux/arm64`.
- Chỉ các bản phát hành ổn định của upstream được xuất bản. Bản phát hành trước và các dòng phiên bản cũ không được build tự động.
- Trang [Releases](https://github.com/malonzhao/n8n-i18n/releases) liệt kê các phiên bản đã xuất bản. Trong môi trường production, hãy cố định một tag phiên bản để việc nâng cấp chỉ diễn ra khi bạn quyết định.

## Cách hoạt động

Một pipeline GitHub Actions chạy mỗi 6 giờ và đi qua bốn giai đoạn:

1. **Đồng bộ**: lấy bản phát hành ổn định mới nhất của n8n và chuyển submodule `n8n` của kho này đến commit của release tag đó. Submodule là mốc phiên bản cho các giai đoạn sau.
2. **Dịch**: trích xuất các chuỗi giao diện tiếng Anh của phiên bản đó và chỉ dịch các chuỗi mới hoặc đã thay đổi sang từng ngôn ngữ. Các chuỗi đã bị xóa ở upstream cũng được xóa khỏi bản dịch. Kết quả được commit vào `locales/`.
3. **Xuất bản**: tạo một tag cùng tên với tag của upstream, chẳng hạn `n8n@X.Y.Z`, và một GitHub Release.
4. **Build**: checkout mã nguồn upstream của phiên bản đó và áp dụng i18n overlay. Overlay thêm vào trình soạn thảo một script khởi động nhỏ và một bộ nạp ngôn ngữ, đồng thời đóng gói bản dịch dưới dạng tệp tĩnh. Sau đó toàn bộ n8n được biên dịch và đóng gói bằng quy trình build Docker của upstream cho cả hai kiến trúc.

Khi bản phát hành mới nhất đã được xuất bản, pipeline dừng sau giai đoạn đầu tiên. Khi chạy, trình soạn thảo đọc ngôn ngữ mặc định từ thiết lập của máy chủ và nạp bản dịch tương ứng trước khi khởi động.

Cấu trúc kho:

- `config.json`: các ngôn ngữ, bảng thuật ngữ của chúng và thiết lập dịch.
- `scripts/`: các script tạo nguồn dịch, dịch, hợp nhất kết quả và áp dụng overlay.
- `overlay/`: các tệp mà overlay thêm vào trình soạn thảo.
- `locales/` và `state/`: bản dịch và trạng thái dịch của từng ngôn ngữ.
- `n8n/`: kho n8n của upstream dưới dạng submodule.
- `.github/workflows/`: pipeline và các giai đoạn của nó; mỗi giai đoạn cũng có thể chạy thủ công.

## Giấy phép

n8n được phát triển bởi n8n GmbH. Mã nguồn của nó, và do đó các image được build từ mã nguồn này, tuân theo giấy phép của upstream: [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) và [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md). Hãy sử dụng các image theo cùng điều khoản với image n8n chính thức. "n8n" là nhãn hiệu của n8n GmbH, và dự án này chỉ dùng tên đó để chỉ phần mềm gốc.
