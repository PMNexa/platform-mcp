# Tính năng hiện có của platform-mcp

Tóm tắt những gì module đang làm được, tính đến commit `ceeb348` (12/2026).
Chi tiết kỹ thuật ở [AGENTS.md](../AGENTS.md), hướng dẫn kết nối từng client ở
[README.md](../README.md).

platform-mcp là module dùng chung (backend Django + frontend React), app chủ
(host) cài vào là có MCP server, không phải viết gì thêm cho từng resource.

## 1. MCP server

| Tính năng | Nội dung |
|---|---|
| Endpoint | `POST /api/v1/mcp`, transport Streamable HTTP không trạng thái: mỗi request một message hoặc batch JSON-RPC, trả JSON (không SSE, không session; `GET` → 405). |
| Phương thức | `initialize`, `ping`, `tools/list`, `tools/call`. Phiên bản giao thức: `2025-06-18`, `2025-03-26`, `2024-11-05`. |
| Tool tự sinh theo resource | Mỗi `BaseViewSet` của platform-core có `register_model_endpoint` được tự sinh `<resource>_schema/_list/_get/_create/_update/_delete`, thêm `_link/_unlink` nếu có quan hệ many-to-many. Tên lấy từ đoạn cuối URL (`/api/v1/check-ins` → `check_ins_list`). |
| Lọc theo quyền người gọi | Chỉ liệt kê tool người gọi dùng được: không đọc được `schema` thì ẩn cả resource; `_create/_update/_delete/_link/_unlink` ẩn theo `can` trong schema (RBAC của platform-core). |
| Giới hạn resource | `MCP_RESOURCES` (danh sách tên) để chỉ mở một phần; `*` hoặc bỏ trống = mọi resource. `mcp_enabled = False` trên viewset để ẩn một resource. |
| Tool tuỳ biến | App nào có `mcp_tools.py` (danh sách `TOOLS`: `name`, `description`, `inputSchema`, `method` + `path`) thì endpoint đó thành tool, cho cả endpoint không phải `BaseViewSet` (báo cáo, settings, hành động). Module không cần import platform-mcp. Luôn được liệt kê, không lọc theo `MCP_RESOURCES`. |
| Annotation | Mọi tool có `title`, `readOnlyHint`, `destructiveHint`, `openWorldHint` (đủ yêu cầu của thư mục connector Claude và ChatGPT). Host sửa được bằng `MCP_TOOL_ANNOTATIONS`. |
| Chỉ dẫn cho AI | `initialize` trả `MCP_INSTRUCTIONS` của host + `mcp_instructions.md` của từng app đã cài, nên client chỉ có kết nối (app điện thoại, connector) vẫn biết dùng tool. |
| Chạy như người gọi | Mỗi lần gọi tool là một sub-request vào đúng REST API với user của người gọi: quyền, phạm vi dữ liệu, validate và định dạng lỗi giống hệt API. Lỗi API thành kết quả `isError` (`HTTP <mã>: <body>`), API crash thành `HTTP 500` của riêng tool đó. |

## 2. Xác thực

| Cách | Nội dung |
|---|---|
| Token cá nhân (PAT) | Tiền tố `MCP_TOKEN_PREFIX` (mặc định `pat_`) + 40 ký tự ngẫu nhiên; chỉ lưu SHA-256; hiện một lần; có hạn dùng, `last_used_at` (ghi tối đa 1 lần/phút); thu hồi từng token. |
| OAuth 2.1 | Cho client không đặt được header tĩnh (connector Claude, ChatGPT, Gemini, Claude Code không `--header`): metadata `/.well-known/oauth-protected-resource` + `/.well-known/oauth-authorization-server`, đăng ký client động (RFC 7591), PKCE S256 bắt buộc, trang đồng ý, refresh token `mcprt_` xoay vòng (30 ngày trượt), access token `mcpat_` 1 giờ, thu hồi (RFC 7009). Có throttle theo IP cho `register` và `token`. |
| Header 401 | Mọi 401 ở endpoint MCP có `WWW-Authenticate: Bearer resource_metadata="…"` để client tự tìm đường đăng nhập. |
| JWT của host | Token đăng nhập thường của platform-auth vẫn dùng được ở endpoint MCP. |
| Phạm vi an toàn | PAT và token OAuth chỉ dùng được ở endpoint MCP, không gọi được REST API khác, không tạo / thu hồi được token hay app khác (lộ token không tự nhân bản được). |
| Xác minh ChatGPT | `/.well-known/openai-apps-challenge` trả `MCP_OPENAI_APPS_CHALLENGE` (404 nếu không đặt). |

## 3. Agent skills

- App nào có `mcp_skills/<tên>/SKILL.md` (kèm file tham chiếu) thì được phục vụ công khai, không cần đăng ký.
- `GET /api/v1/mcp/skills`: trang cài đặt dạng markdown. Dán một câu `Install the <server> skills from <url>` vào AI là nó tự kiểm kết nối MCP, tải từng skill về thư mục skill của client (Claude Code, Codex, hoặc `.claude/skills/` của dự án), hỏi trước khi ghi đè.
- `GET /api/v1/mcp/skills/<tên>/<file>`: tải từng file, không ra ngoài thư mục skill.
- File được điền sẵn `{{app_url}}`, `{{mcp_url}}`, `{{skills_url}}`, `{{tokens_url}}`, `{{server_name}}`.

## 4. Giao diện (`platform-mcp-frontend`)

| Màn | Nội dung |
|---|---|
| **MCP access** (`/mcp`, mục menu bên) | Tên server + số tool (hỏi chính MCP server); tạo / thu hồi PAT; danh sách app đã kết nối qua OAuth và ngắt kết nối; một câu lệnh cài skills. |
| Hướng dẫn kết nối (wizard) | Chọn client theo nhóm (chat, editor, dòng lệnh, khác): Claude, ChatGPT, Gemini, Cursor, VS Code, Windsurf, Claude Code, Codex CLI, Gemini CLI, Claude Desktop (file config), client bất kỳ. Từng bước có URL / snippet điền sẵn, ảnh chụp cho app chat, tạo token ngay trong bước. Tự nhận "Đã kết nối" (theo dõi app OAuth mới hoặc `last_used_at` của token, mỗi 4 giây, tối đa 15 phút) rồi gợi ý câu hỏi đầu tiên. Dùng lại được trong onboarding của host. |
| Trang đồng ý OAuth (`/mcp/authorize`) | Nằm sau trang đăng nhập của host; client hoặc redirect URI sai thì báo trên trang, không chuyển hướng. |
| Đa ngôn ngữ | Tiếng Anh + tiếng Việt cho các màn trên và thông báo của server. |

Ba thứ host gắn vào: `createMcpNavItems`, `createMcpRoutes`, `McpConnectGuide`.

## 5. Cấu hình (đều tuỳ chọn)

`MCP_SERVER_NAME`, `MCP_SERVER_VERSION`, `MCP_INSTRUCTIONS`, `MCP_RESOURCES`,
`MCP_TOOL_ANNOTATIONS`, `MCP_TOKEN_PREFIX`, `MCP_PUBLIC_URL` (khi proxy đổi
Host / scheme), `MCP_TOKENS_PAGE`, `MCP_OAUTH_AUTHORIZE_PAGE`,
`MCP_OAUTH_ACCESS_TOKEN_TTL`, `MCP_OAUTH_REFRESH_TOKEN_DAYS`,
`MCP_OAUTH_REGISTER_RATE`, `MCP_OAUTH_TOKEN_RATE`, `MCP_OPENAI_APPS_CHALLENGE`.

## 6. Chưa có / giới hạn đã biết

- Chỉ có tools: chưa có MCP `resources`, `prompts`, SSE / session, thông báo server → client.
- OAuth: chưa phát hiện dùng lại refresh token cũ (chỉ báo lỗi), chưa hỗ trợ Client ID Metadata Documents (client phải đăng ký), chỉ một scope `mcp`.
- PAT chỉ mang `id` người dùng (`ActorStub`): view nào cần đối tượng `User` thật sẽ lỗi khi gọi bằng PAT.
- Module gắn dưới một tiền tố gateway mà backend không thấy thì đường dẫn tool sẽ 404.
- Hướng dẫn client: Claude, ChatGPT, Gemini đã kiểm đầu cuối (10/2026); các client dùng token chưa kiểm đầu cuối.
- Endpoint token, grant, OAuth trong OpenAPI mới có docstring, chưa có `@extend_schema`.
