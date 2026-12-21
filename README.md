# Awesome n8n Vietnam (Workflow Templates & Remote MCP)

Tổng hợp các mẫu workflow **n8n** thực chiến, công cụ miễn phí và tài nguyên **Remote MCP** dành cho cộng đồng tự động hóa, lập trình viên và doanh nghiệp tại Việt Nam.

A curated list of practical **n8n** workflow templates, **Remote MCP** blueprints, and free developer utilities for the Vietnamese automation community.

> Toàn bộ mẫu bên dưới đều hỗ trợ xem sơ đồ luồng trực quan, sao chép JSON trực tiếp hoặc tải file `.json` miễn phí (không cần đăng ký tài khoản) tại **[TaiVPS n8n Template Library](https://taivps.net/n8n-templates)**.

## Mục lục

- [Remote MCP & AI Agent](#remote-mcp--ai-agent)
- [Bán hàng, Thanh toán VietQR & CSKH Việt Nam](#bán-hàng-thanh-toán-vietqr--cskh-việt-nam)
- [SEO, WordPress & Nội dung](#seo-wordpress--nội-dung)
- [DevOps, Giám sát & Proxy](#devops-giám-sát--proxy)
- [Công cụ miễn phí & Tài nguyên MCP](#công-cụ-miễn-phí--tài-nguyên-mcp)

## Remote MCP & AI Agent

- [Remote MCP Server cho Claude Desktop & Cursor](https://taivps.net/n8n-templates/mcp-server-claude-cursor-tools) — Biến n8n thành Remote MCP Server qua HTTPS để Claude Desktop, Cursor và các AI Client gọi tool tự động.
- [Chatbot AI RAG Đọc Dữ Liệu Google Sheets & API](https://taivps.net/n8n-templates/rag-chatbot-google-sheets-pinecone) — Nhận câu hỏi, tra cứu dữ liệu bảng giá/tồn kho từ API hoặc Sheets và trả lời có cấu trúc.
- [AI Tóm Tắt Ghi Chú & Giao Việc Về Telegram](https://taivps.net/n8n-templates/ai-meeting-summarizer-telegram) — Tách action items từ nội dung họp/ticket và đẩy thông báo gọn vào nhóm Telegram.
- [Cầu Nối Remote MCP Builder & Health Check](https://taivps.net/n8n-templates/mcp-meta-workflow-builder-webhook) — Endpoint trung gian cho AI coding (Cursor/Windsurf) kiểm tra trạng thái và kích hoạt sub-workflow.
- [Build Your First AI Agent](https://taivps.net/n8n-templates/n8n-build-your-first-ai-agent) — Kịch bản khởi đầu hoàn chỉnh với AI Agent, HTTP Request Tool và RSS Feed Tool.

## Bán hàng, Thanh toán VietQR & CSKH Việt Nam

- [Nhận Biến Động Số Dư VietQR -> Kích Hoạt Đơn](https://taivps.net/n8n-templates/vietqr-sepay-casso-auto-order) — Lắng nghe webhook chuyển khoản ngân hàng, tách mã đơn hàng bằng Regex và tự duyệt đơn.
- [Tự Động Trả Lời Zalo OA & Lưu Lead CRM](https://taivps.net/n8n-templates/zalo-oa-cskh-auto-reply-crm) — Phân loại câu hỏi khách hàng trên Zalo OA và ghi thông tin lead vào CRM / Google Sheets.
- [Báo Đơn Shopee / TikTok Shop Mới Về Telegram](https://taivps.net/n8n-templates/shopee-tiktokshop-new-order-tele) — Tổng hợp đơn hàng mới từ sàn TMĐT và thông báo tức thì tới Telegram chủ shop.
- [Đồng Bộ Khách Hàng Facebook Lead Ads Về Telegram](https://taivps.net/n8n-templates/lead-form-facebook-crm-notify) — Chuẩn hóa số điện thoại VN (+84) và thông báo đội sale liên hệ nhanh.

## SEO, WordPress & Nội dung

- [Đăng Bài Chuẩn SEO Tự Động Lên WordPress REST API](https://taivps.net/n8n-templates/auto-seo-wordpress-wordpress-rest) — Nhận JSON bài viết, chuẩn hóa slug và đẩy bản nháp/xuất bản qua WordPress Application Password.
- [Auto Submit URL Mới Lên IndexNow (Bing / Yandex)](https://taivps.net/n8n-templates/gsc-indexnow-ping-automation) — Tự động ping API IndexNow ngay khi đăng bài mới.
- [Kéo Tin RSS Mới Tự Động Đăng Kênh Telegram](https://taivps.net/n8n-templates/auto-post-telegram-fanpage-rss) — Lọc nội dung mới từ RSS/sitemap và đăng tóm tắt kèm link canonical.
- [Theo Dõi Video Mới Đối Thủ TikTok / YouTube](https://taivps.net/n8n-templates/youtube-tiktok-competitor-tracker) — Cảnh báo khi kênh theo dõi ra video mới có lượt tương tác cao.
- [Tra cứu trạng thái video Kling bằng mã tác vụ cũ](https://github.com/AceDataCloud/KlingN8N/blob/f47c2a0ea59a5f47ebef54de3aedd3c801a37cc7/examples/query-existing-task.json) — Workflow n8n chạy thủ công để lấy trạng thái hoặc video đã hoàn tất bằng mã tác vụ ban đầu. Cần node Kling Video và thông tin xác thực Ace Data Cloud.

## DevOps, Giám sát & Proxy

- [Giám Sát Uptime Website & SSL Hết Hạn 24/7](https://taivps.net/n8n-templates/uptime-monitor-ssl-telegram-alert) — Kiểm tra HTTP status định kỳ và báo Telegram khi lỗi 5xx hoặc timeout.
- [Kiểm Tra Live/Die Pool Proxy Việt Nam Tự Động](https://taivps.net/n8n-templates/proxy-rotation-health-check-pool) — Phân tích danh sách proxy và xuất JSON sạch cho tác vụ tự động.
- [Cảnh Báo Đầy Ổ Đĩa VPS & Trạng Thái Backup](https://taivps.net/n8n-templates/docker-disk-backup-warning-bot) — Cảnh báo Telegram khi dung lượng ổ đĩa vượt ngưỡng 85%.
- [Báo Cập Nhật Phiên Bản Mới Sang Discord & Telegram](https://taivps.net/n8n-templates/github-release-discord-webhook) — Định dạng bản tin release/deploy gọn gàng cho team kỹ thuật.

## Công cụ miễn phí & Tài nguyên MCP

- [TaiVPS MCP Server (Remote & Local Stdio)](https://taivps.net/mcp-server) — Hướng dẫn kết nối Claude Desktop, Cursor, Windsurf với Cloud VPS, Managed n8n, Proxy VN và Tên miền qua Model Context Protocol.
- [Kiểm tra Proxy Online Miễn Phí (HTTP/HTTPS & SOCKS5)](https://taivps.net/kiem-tra-proxy) — Kiểm tra live/die, ping (ms), exit IP, ISP và phân loại IP dân cư/datacenter tối đa 10 proxy mỗi lượt (không lưu thông tin đăng nhập).
- [Phòng Lab Benchmark & Đo Ping VPS Việt Nam](https://taivps.net/benchmark-vps-viet-nam) — Số liệu TCP RTT thực tế kèm công cụ đo ping trực tiếp từ trình duyệt.
- [Máy Tính RAM Server Game (Minecraft / FiveM / Palworld)](https://taivps.net/tinh-ram-server-game) — Ước tính RAM/vCPU/NVMe và tự sinh câu lệnh Aikar's JVM Flags.

## Đóng góp

Xem [CONTRIBUTING.md](CONTRIBUTING.md) để gửi thêm mẫu workflow sạch (không chứa API key hay dữ liệu nhạy cảm).
