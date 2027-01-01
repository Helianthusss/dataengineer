# Nền tảng hệ thống dữ liệu · Data Systems Foundations

Khóa học mở của **Nitro-AILab** về cách các hệ thống dữ liệu hoạt động: lưu trữ, mã hóa, nhân bản, phân vùng, giao dịch, hệ phân tán, xử lý theo lô và theo luồng. Mỗi bài gồm một **bài viết** trên website của lab và một **Jupyter notebook** trong repo này. Notebook tự cài đặt và mô phỏng các ý tưởng chính bằng Python thuần, từng hàm nhỏ một, để người mới học có thể chạy và sửa từng bước.

*An open course by **Nitro-AILab** on how data systems work. Each lesson has an article on the lab's website and a Jupyter notebook in this repository that implements and simulates the key ideas in plain Python, one small function at a time. English summary below.*

## Tài liệu đọc

Khóa học đi theo từng chương của cuốn **Designing Data-Intensive Applications** (Martin Kleppmann, O'Reilly, 2017). Bài viết và notebook là **ghi chú học tập do lab tự viết**, với ví dụ, sơ đồ và code riêng. Chúng không phải bản dịch, không chứa nội dung sách và không thay thế được sách. Repo này không chứa và sẽ không nhận bất kỳ bản sao nào của sách; hãy mua hoặc mượn bản chính thức. Khóa học không liên kết với tác giả hay nhà xuất bản.

## Mục lục

| Bài | Chủ đề | Chương sách | Bài viết | Notebook | Colab |
|---|---|---|---|---|---|
| 1 | Hệ thống dữ liệu tốt là gì? Tin cậy, mở rộng, bảo trì | tr. 3–25 | [Bài viết](https://nitro-ailab.web.app/course-lesson?id=ds-01-reliable-scalable-maintainable) | [`bai-01-tin-cay-mo-rong-bao-tri.ipynb`](notebooks/bai-01-tin-cay-mo-rong-bao-tri.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-01-tin-cay-mo-rong-bao-tri.ipynb) |
| 2 | Mô hình dữ liệu và ngôn ngữ truy vấn | tr. 27–67 | [Bài viết](https://nitro-ailab.web.app/course-lesson?id=ds-02-data-models) | [`bai-02-mo-hinh-du-lieu.ipynb`](notebooks/bai-02-mo-hinh-du-lieu.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-02-mo-hinh-du-lieu.ipynb) |
| 3 | Lưu trữ và truy xuất: log, LSM-tree, B-tree và kho cột | tr. 69–109 | [Bài viết](https://nitro-ailab.web.app/course-lesson?id=ds-03-storage-retrieval) | [`bai-03-luu-tru-truy-xuat.ipynb`](notebooks/bai-03-luu-tru-truy-xuat.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-03-luu-tru-truy-xuat.ipynb) |
| 4 | Mã hóa dữ liệu và tiến hóa lược đồ | tr. 111–143 | [Bài viết](https://nitro-ailab.web.app/course-lesson?id=ds-04-encoding-evolution) | [`bai-04-ma-hoa-tien-hoa.ipynb`](notebooks/bai-04-ma-hoa-tien-hoa.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-04-ma-hoa-tien-hoa.ipynb) |
| 5 | Nhân bản dữ liệu | tr. 151–197 | [Bài viết](https://nitro-ailab.web.app/course-lesson?id=ds-05-replication) | [`bai-05-nhan-ban.ipynb`](notebooks/bai-05-nhan-ban.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-05-nhan-ban.ipynb) |
| 6 | Phân vùng dữ liệu | tr. 199–219 | [Bài viết](https://nitro-ailab.web.app/course-lesson?id=ds-06-partitioning) | [`bai-06-phan-vung.ipynb`](notebooks/bai-06-phan-vung.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-06-phan-vung.ipynb) |
| 7 | Giao dịch và các mức cô lập | tr. 221–271 | [Bài viết](https://nitro-ailab.web.app/course-lesson?id=ds-07-transactions) | [`bai-07-giao-dich.ipynb`](notebooks/bai-07-giao-dich.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-07-giao-dich.ipynb) |
| 8 | Những rắc rối của hệ phân tán | tr. 273–319 | [Bài viết](https://nitro-ailab.web.app/course-lesson?id=ds-08-distributed-trouble) | [`bai-08-he-phan-tan.ipynb`](notebooks/bai-08-he-phan-tan.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-08-he-phan-tan.ipynb) |
| 9 | Nhất quán và đồng thuận | tr. 321–383 | [Bài viết](https://nitro-ailab.web.app/course-lesson?id=ds-09-consistency-consensus) | [`bai-09-nhat-quan-dong-thuan.ipynb`](notebooks/bai-09-nhat-quan-dong-thuan.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-09-nhat-quan-dong-thuan.ipynb) |
| 10 | Xử lý theo lô: từ Unix đến MapReduce và dataflow | tr. 389–437 | [Bài viết](https://nitro-ailab.web.app/course-lesson?id=ds-10-batch-processing) | [`bai-10-xu-ly-theo-lo.ipynb`](notebooks/bai-10-xu-ly-theo-lo.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-10-xu-ly-theo-lo.ipynb) |
| 11 | Xử lý luồng | tr. 439–487 | [Bài viết](https://nitro-ailab.web.app/course-lesson?id=ds-11-stream-processing) | [`bai-11-xu-ly-luong.ipynb`](notebooks/bai-11-xu-ly-luong.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-11-xu-ly-luong.ipynb) |
| 12 | Tương lai của hệ thống dữ liệu | tr. 489–551 | [Bài viết](https://nitro-ailab.web.app/course-lesson?id=ds-12-future) | [`bai-12-tuong-lai.ipynb`](notebooks/bai-12-tuong-lai.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-12-tuong-lai.ipynb) |

## Cách chạy

**Cách nhanh nhất:** bấm nút *Open in Colab* ở bảng trên, rồi chạy lần lượt từng ô (Shift + Enter).

**Trên máy cá nhân:**

```bash
git clone https://github.com/Helianthusss/dataengineer.git
cd dataengineer
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Notebook chỉ dùng thư viện chuẩn của Python, `numpy`, `pandas` và `matplotlib`. Mọi phép ngẫu nhiên đều có `seed` cố định nên kết quả khớp với số liệu trong bài viết.

## Cách học mỗi bài

1. Đọc chương tương ứng trong sách.
2. Đọc bài viết trên website: phần giải thích, ví dụ và sơ đồ.
3. Chạy notebook từng bước, đọc phần giải thích trước mỗi ô, thử đổi tham số.
4. Làm phần bài tập cuối notebook.

## Cấu trúc repo

```
notebooks/        mỗi bài một notebook, đã chạy sẵn kèm kết quả
requirements.txt  thư viện cần cài khi chạy trên máy
LICENSE           giấy phép MIT cho code
```

## Góp ý

Thấy lỗi hoặc có ý tưởng bài tập hay? Hãy mở *Issue* hoặc gửi *Pull Request*.

## Giấy phép

Code trong notebook: **MIT** (xem `LICENSE`). Phần chữ và hình do lab viết: **CC BY 4.0**, được dùng lại nếu ghi nguồn "Nitro-AILab, Nền tảng hệ thống dữ liệu".

---

## English

**Reading.** The course follows the chapters of *Designing Data-Intensive Applications* (Martin Kleppmann, O'Reilly, 2017). The articles and notebooks are the lab's own study notes, with original examples, diagrams and code. They are not a translation, contain no text from the book and do not replace it. This repository does not and will not host any copy of the book; please buy or borrow an official copy. The course is not affiliated with the author or the publisher.

| # | Topic | Book chapter | Article | Notebook | Colab |
|---|---|---|---|---|---|
| 1 | What makes a data system good? Reliability, scalability, maintainability | pp. 3–25 | [Article](https://nitro-ailab.web.app/course-lesson?id=ds-01-reliable-scalable-maintainable) | [`bai-01-tin-cay-mo-rong-bao-tri.ipynb`](notebooks/bai-01-tin-cay-mo-rong-bao-tri.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-01-tin-cay-mo-rong-bao-tri.ipynb) |
| 2 | Data models and query languages | pp. 27–67 | [Article](https://nitro-ailab.web.app/course-lesson?id=ds-02-data-models) | [`bai-02-mo-hinh-du-lieu.ipynb`](notebooks/bai-02-mo-hinh-du-lieu.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-02-mo-hinh-du-lieu.ipynb) |
| 3 | Storage and retrieval: logs, LSM-trees, B-trees and column stores | pp. 69–109 | [Article](https://nitro-ailab.web.app/course-lesson?id=ds-03-storage-retrieval) | [`bai-03-luu-tru-truy-xuat.ipynb`](notebooks/bai-03-luu-tru-truy-xuat.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-03-luu-tru-truy-xuat.ipynb) |
| 4 | Encoding and schema evolution | pp. 111–143 | [Article](https://nitro-ailab.web.app/course-lesson?id=ds-04-encoding-evolution) | [`bai-04-ma-hoa-tien-hoa.ipynb`](notebooks/bai-04-ma-hoa-tien-hoa.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-04-ma-hoa-tien-hoa.ipynb) |
| 5 | Replication | pp. 151–197 | [Article](https://nitro-ailab.web.app/course-lesson?id=ds-05-replication) | [`bai-05-nhan-ban.ipynb`](notebooks/bai-05-nhan-ban.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-05-nhan-ban.ipynb) |
| 6 | Partitioning | pp. 199–219 | [Article](https://nitro-ailab.web.app/course-lesson?id=ds-06-partitioning) | [`bai-06-phan-vung.ipynb`](notebooks/bai-06-phan-vung.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-06-phan-vung.ipynb) |
| 7 | Transactions and isolation levels | pp. 221–271 | [Article](https://nitro-ailab.web.app/course-lesson?id=ds-07-transactions) | [`bai-07-giao-dich.ipynb`](notebooks/bai-07-giao-dich.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-07-giao-dich.ipynb) |
| 8 | The trouble with distributed systems | pp. 273–319 | [Article](https://nitro-ailab.web.app/course-lesson?id=ds-08-distributed-trouble) | [`bai-08-he-phan-tan.ipynb`](notebooks/bai-08-he-phan-tan.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-08-he-phan-tan.ipynb) |
| 9 | Consistency and consensus | pp. 321–383 | [Article](https://nitro-ailab.web.app/course-lesson?id=ds-09-consistency-consensus) | [`bai-09-nhat-quan-dong-thuan.ipynb`](notebooks/bai-09-nhat-quan-dong-thuan.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-09-nhat-quan-dong-thuan.ipynb) |
| 10 | Batch processing: from Unix to MapReduce and dataflow | pp. 389–437 | [Article](https://nitro-ailab.web.app/course-lesson?id=ds-10-batch-processing) | [`bai-10-xu-ly-theo-lo.ipynb`](notebooks/bai-10-xu-ly-theo-lo.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-10-xu-ly-theo-lo.ipynb) |
| 11 | Stream processing | pp. 439–487 | [Article](https://nitro-ailab.web.app/course-lesson?id=ds-11-stream-processing) | [`bai-11-xu-ly-luong.ipynb`](notebooks/bai-11-xu-ly-luong.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-11-xu-ly-luong.ipynb) |
| 12 | The future of data systems | pp. 489–551 | [Article](https://nitro-ailab.web.app/course-lesson?id=ds-12-future) | [`bai-12-tuong-lai.ipynb`](notebooks/bai-12-tuong-lai.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Helianthusss/dataengineer/blob/master/notebooks/bai-12-tuong-lai.ipynb) |

**Running.** Click *Open in Colab*, or clone the repository, `pip install -r requirements.txt` and start `jupyter lab`. Notebooks use only the Python standard library, `numpy`, `pandas` and `matplotlib`, with fixed random seeds. Notebook text is in Vietnamese; the English article for each lesson is on the website (switch language with the EN button).

**Licence.** Code: MIT. Text and figures written by the lab: CC BY 4.0.
