# Ví dụ tin nhắn

Các mẫu dưới đây đã bỏ tên thật, host nội bộ và thông tin đăng nhập. Dùng để bắt nhịp, không chép nguyên.

## Update status gửi cấp trên (mở trang trọng, thân ngắn)

```
@Lead cc @PM
Em gửi update PROD – 18/12:
Done:
• Data: 12/18 bộ đã lên PROD, đủ Training và TEST.
• Model: 23 model đã publish đúng project. Có data thì gắn lineage, còn lại up dạng base model.
• [Blocker Resolved] PROD không chạy được job vì pipeline chờ Ops cấp quyền. Ops đã cấp và redeploy, giờ job chạy bình thường.

In progress:
• 3 bộ data còn lại đang upload.
• Bộ 45GB chậm, job restart 3 lần, khả năng thiếu scratch. Còn fail thì em nhờ Ops nâng.

Next:
• Push 2 model còn lại khi data xong.
• Mở PR seg/pose vào dev.
```

## Trả lời nhanh trong thread

```
Yep, workflow hằng ngày giờ đã stable. Còn lỗi infra phát sinh và phần tối ưu (cache hot data) thì t vẫn dev song song nhé.
```

```
ko có blocker gì lát xong
```

## Bàn giao trong group ngang hàng (xưng "t")

```
@A @B cc @C
T gửi bàn giao X nhé. Vì bàn giao gấp nên còn một số việc làm dở, t để lại hết dưới dạng branch wip/* + docs để A dễ take over.

Tài liệu: branch wip/handover-…, folder docs/handover/…/
<link>
• PLATFORM.md: đọc trước, map toàn hệ thống
• HANDOVER.md: status + việc gấp + list branch wip/*

Việc làm dở (wip):
• wip/feature-a: xong code + test, chưa PR. Gấp nhất vì …
• wip/feature-b: chưa merge, review còn 4 điểm (HANDOVER-b.md).

Gấp:
• … -> nhờ Ops …

Còn lại:
• PR cũ … abandon giúp t.

Có gì ping t nha.
```
