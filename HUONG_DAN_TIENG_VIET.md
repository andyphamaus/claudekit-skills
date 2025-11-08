# ClaudeKit Skills - Hướng Dẫn Tiếng Việt

## 📚 ClaudeKit Skills là gì?

**ClaudeKit Skills** là một bộ sưu tập các "kỹ năng" (skills) được thiết kế đặc biệt cho Claude Code Agent. Mỗi skill là một quy trình làm việc chuyên biệt giúp Claude thực hiện các tác vụ phức tạp, nhiều bước một cách chính xác và đáng tin cậy.

### 🎯 Khái niệm cốt lõi

**Agent Skills** hoạt động như một hệ thống "onboarding" (giới thiệu công việc) cho Claude:
- Giống như khi bạn huấn luyện một nhân viên mới
- Cung cấp hướng dẫn chi tiết, quy trình làm việc
- Kèm theo các tài liệu tham khảo và mã nguồn mẫu
- Sử dụng kiến trúc filesystem để tổ chức thông tin

### 💡 Tại sao cần Skills?

Skills cho phép Claude:
- **Thực hiện tác vụ phức tạp**: Không chỉ là prompt đơn giản, mà là cả quy trình làm việc
- **Progressive Disclosure**: Tải thông tin từng giai đoạn khi cần, tiết kiệm context
- **Chuyên môn hóa**: Mỗi skill tập trung vào một lĩnh vực cụ thể
- **Tái sử dụng**: Một lần cấu hình, sử dụng nhiều lần

---

## 📦 Danh sách Skills có sẵn

### 🔐 Xác thực & Bảo mật
- **better-auth** - Framework xác thực TypeScript hỗ trợ email/password, OAuth, 2FA, passkeys

### 🤖 AI & Phát triển Agent
- **google-adk-python** - Google Agent Development Kit để xây dựng AI agents với tool integration
- **ai-multimodal** - Xử lý đa phương tiện với Gemini API (audio, video, image, PDF)

### 🌐 Phát triển Web
- **web-frameworks** - Next.js, Turborepo, RemixIcon
- **ui-styling** - shadcn/ui, Tailwind CSS, canvas design
- **chrome-devtools** - Tự động hóa trình duyệt với Puppeteer

### ☁️ Cloud & DevOps
- **devops** - Cloudflare, Docker, Google Cloud Platform
- **databases** - MongoDB và PostgreSQL

### 🛠️ Công cụ phát triển
- **claude-code** - Hướng dẫn đầy đủ về Claude Code
- **mcp-builder** - Xây dựng MCP servers (Python/TypeScript)
- **repomix** - Đóng gói repository thành file AI-friendly

### 🧪 Chất lượng code
- **code-review** - Quy trình review code
- **debugging** - Các kỹ thuật debug chuyên sâu
  - defense-in-depth
  - root-cause-tracing
  - systematic-debugging
  - verification-before-completion

### 📄 Xử lý tài liệu
- **docx** - Tạo/chỉnh sửa Word documents
- **pdf** - Xử lý PDF files
- **pptx** - Tạo PowerPoint presentations
- **xlsx** - Xử lý Excel spreadsheets

### 🛍️ E-commerce
- **shopify** - Xây dựng Shopify apps, extensions, themes

### 🧠 Tư duy & Giải quyết vấn đề
- **sequential-thinking** - Tư duy tuần tự cho vấn đề phức tạp
- **collision-zone-thinking** - Kết hợp các khái niệm không liên quan
- **inversion-exercise** - Đảo ngược giả định
- **meta-pattern-recognition** - Nhận dạng mẫu ở nhiều lĩnh vực
- **scale-game** - Test ở các quy mô cực đoan
- **simplification-cascades** - Đơn giản hóa hệ thống
- **when-stuck** - Khi gặp khó khăn

### 🔧 Meta Skills
- **skill-creator** - Tạo skills mới

---

## 🚀 Cài đặt & Sử dụng

### Bước 1: Clone Repository

```bash
# Clone toàn bộ repository
git clone https://github.com/mrgoonie/claudekit-skills.git

# Hoặc copy các skills cụ thể vào project của bạn
cp -r claudekit-skills/.claude/skills/[skill-name] your-project/.claude/skills/
```

### Bước 2: Cài đặt Dependencies

#### A. Cài đặt tất cả (Khuyến nghị)

```bash
# Tạo virtual environment
python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Cài đặt Python packages (chỉ ai-multimodal cần)
pip install -r .claude/skills/ai-multimodal/scripts/requirements.txt

# Cài đặt test dependencies
pip install pytest pytest-cov pytest-mock
```

#### B. Cài đặt theo từng skill

```bash
cd .claude/skills/ai-multimodal/scripts
pip install -r requirements.txt
```

#### C. Cài đặt system tools

**Linux/Ubuntu:**
```bash
sudo apt-get update
sudo apt-get install -y ffmpeg imagemagick postgresql-client

# Node.js tools
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
npm install -g pnpm wrangler repomix @shopify/cli
```

**macOS:**
```bash
brew install ffmpeg imagemagick postgresql node
npm install -g pnpm wrangler repomix @shopify/cli
```

**Windows:**
```powershell
choco install ffmpeg imagemagick nodejs
npm install -g pnpm wrangler repomix @shopify/cli
```

### Bước 3: Cấu hình Environment Variables

Skills sử dụng thứ tự ưu tiên sau:
1. **process.env** (ưu tiên cao nhất)
2. **`.claude/skills/{skill-name}/.env`** (config riêng cho skill)
3. **`.claude/skills/.env`** (config chung cho skills)
4. **`.claude/.env`** (config toàn cục)

Ví dụ với `ai-multimodal`:
```bash
# Tạo file .env
echo "GEMINI_API_KEY=your_api_key_here" > .claude/skills/ai-multimodal/.env
```

### Bước 4: Sử dụng Skills

#### Trong Claude Code:

1. Mở Claude Code
2. Connect repository của bạn
3. Chọn skill phù hợp với task:
   - Gõ `/` để xem các slash commands
   - Hoặc yêu cầu Claude thực hiện task, Claude sẽ tự động chọn skill phù hợp

#### Ví dụ:

```bash
# Yêu cầu Claude xử lý video
"Please extract audio from video.mp4 and create subtitles"
# Claude sẽ tự động sử dụng ai-multimodal skill

# Yêu cầu tạo UI component
"Create a dark mode toggle using shadcn/ui"
# Claude sẽ sử dụng ui-styling skill

# Review code
"Review my authentication implementation"
# Claude sẽ sử dụng code-review skill
```

---

## 🎨 Cách tạo Skill mới

### Bước 1: Sử dụng skill-creator

```bash
# Trong Claude Code
"Use skill-creator to help me create a new skill for [your-domain]"
```

### Bước 2: Cấu trúc thư mục

```
.claude/skills/your-skill-name/
├── SKILL.md              # Hướng dẫn chính
├── README.md             # Tổng quan
├── .env.example          # Environment variables mẫu
├── scripts/              # Python/JS scripts
│   ├── requirements.txt  # Python dependencies
│   └── tests/           # Unit tests
└── references/           # Tài liệu tham khảo
    ├── guide-1.md
    └── guide-2.md
```

### Bước 3: Viết SKILL.md

```markdown
# Your Skill Name

## Mục đích
[Giải thích skill làm gì]

## Khi nào sử dụng
- Tình huống 1
- Tình huống 2

## Quy trình làm việc
1. Bước 1
2. Bước 2
3. Bước 3

## Tools & Dependencies
- Tool 1
- Tool 2

## Examples
[Ví dụ cụ thể]

## Guardrails
- Không làm X
- Luôn kiểm tra Y
```

### Bước 4: Thêm vào skills catalog

Cập nhật file `.claude/skills/skills.json`:

```json
{
  "your-skill-name": {
    "name": "Your Skill Name",
    "description": "Short description",
    "tags": ["tag1", "tag2"],
    "dependencies": ["dep1", "dep2"]
  }
}
```

---

## 💡 Best Practices

### 1. Tổ chức Skills
- **Một skill, một nhiệm vụ**: Giữ skills tập trung vào một lĩnh vực
- **References riêng biệt**: Tách tài liệu tham khảo ra folder `references/`
- **Versioning**: Ghi rõ version của tools/libraries

### 2. Documentation
- **Rõ ràng, cụ thể**: Viết hướng dẫn dễ hiểu
- **Ví dụ thực tế**: Cung cấp examples có thể chạy được
- **Troubleshooting**: Ghi chú các lỗi thường gặp

### 3. Testing
- **Unit tests**: Viết tests cho scripts
- **Integration tests**: Test toàn bộ workflow
- **Error handling**: Xử lý lỗi đầy đủ

### 4. Environment Variables
- **`.env.example`**: Cung cấp template
- **Documentation**: Giải thích từng biến
- **Validation**: Kiểm tra biến bắt buộc

---

## 🔧 Troubleshooting

### Lỗi "externally-managed-environment"

```bash
# Giải pháp: Sử dụng virtual environment
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Lỗi "command not found"

```bash
# Kiểm tra tool có được cài đặt
which ffmpeg
which docker
which node

# Verify version
ffmpeg -version
docker --version
node --version
```

### Permission errors

```bash
# Linux/macOS: Cấp quyền execute
chmod +x .claude/skills/*/scripts/*.py
```

### Dependencies conflict

```bash
# Sử dụng virtual environment riêng cho mỗi skill
cd .claude/skills/your-skill
python3 -m venv venv
source venv/bin/activate
pip install -r scripts/requirements.txt
```

---

## 📖 Tài liệu tham khảo

### Chính thức
- **Claude Code Docs**: https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview
- **GitHub Repository**: https://github.com/mrgoonie/claudekit-skills
- **ClaudeKit Commercial**: https://claudekit.cc

### Blog & Tutorials
- **FAFO Specialist Substack**: https://faafospecialist.substack.com/

### API Keys & Services
- **Google Gemini API**: https://aistudio.google.com/app/apikey
- **Cloudflare**: https://dash.cloudflare.com/
- **Shopify Partners**: https://partners.shopify.com/

---

## 🤝 Contributing

Để đóng góp skills mới:

1. Fork repository
2. Tạo branch: `git checkout -b feature/your-skill-name`
3. Thêm skill vào `.claude/skills/`
4. Viết tests và documentation
5. Submit Pull Request

---

## 📝 Ví dụ sử dụng thực tế

### Ví dụ 1: Xử lý video với ai-multimodal

```bash
# Trong Claude Code
"Please analyze this video and create a summary with timestamps"

# Claude sẽ:
# 1. Sử dụng ai-multimodal skill
# 2. Đọc video bằng Gemini API
# 3. Tạo transcription với timestamps
# 4. Tạo summary theo từng phần
```

### Ví dụ 2: Tạo UI với ui-styling

```bash
"Create a responsive navbar with dark mode toggle using shadcn/ui"

# Claude sẽ:
# 1. Sử dụng ui-styling skill
# 2. Tạo component với Tailwind CSS
# 3. Thêm shadcn/ui components
# 4. Implement dark mode với CSS variables
```

### Ví dụ 3: Deploy lên Cloudflare với devops

```bash
"Deploy this Next.js app to Cloudflare Pages"

# Claude sẽ:
# 1. Sử dụng devops skill
# 2. Kiểm tra wrangler config
# 3. Build app
# 4. Deploy lên Cloudflare Pages
# 5. Cung cấp deployment URL
```

### Ví dụ 4: Debug với systematic-debugging

```bash
"This function is returning undefined, help me debug it"

# Claude sẽ:
# 1. Sử dụng systematic-debugging skill
# 2. Phase 1: Hiểu vấn đề (Understand)
# 3. Phase 2: Thu thập thông tin (Gather)
# 4. Phase 3: Phân tích root cause (Analyze)
# 5. Phase 4: Đề xuất fix (Fix)
```

---

## 🎯 Tips & Tricks

### 1. Combine Multiple Skills
Bạn có thể yêu cầu Claude sử dụng nhiều skills cùng lúc:
```
"Create a Shopify app with authentication using better-auth,
and deploy it to Cloudflare Workers"
```

### 2. Customize Existing Skills
Copy skill và chỉnh sửa cho project của bạn:
```bash
cp -r .claude/skills/web-frameworks .claude/skills/my-custom-framework
# Edit SKILL.md to match your stack
```

### 3. Progressive Disclosure
Skills được tải dần theo nhu cầu, không tốn context upfront:
- Claude chỉ đọc SKILL.md đầu tiên
- References được load khi cần
- Scripts chỉ chạy khi task yêu cầu

### 4. Environment-specific Skills
Tạo skills riêng cho từng môi trường:
```
.claude/skills/
├── deploy-dev/
├── deploy-staging/
└── deploy-production/
```

---

## ⚡ Quick Reference

### Cài đặt nhanh (minimal)
```bash
# Clone repo
git clone https://github.com/mrgoonie/claudekit-skills.git

# Chỉ cần Python skills
pip install google-genai pypdf python-docx markdown Pillow python-dotenv

# Chỉ cần media processing
brew install ffmpeg imagemagick  # macOS
```

### Commands thường dùng
```bash
# List all skills
ls .claude/skills/

# Find skill by keyword
grep -r "authentication" .claude/skills/*/SKILL.md

# Test a skill
cd .claude/skills/ai-multimodal/scripts
python -m pytest tests/ -v

# Check dependencies
cat .claude/skills/*/scripts/requirements.txt
```

### Environment variables quan trọng
```bash
# ai-multimodal
GEMINI_API_KEY=xxx

# devops (Cloudflare)
CLOUDFLARE_API_TOKEN=xxx
CLOUDFLARE_ACCOUNT_ID=xxx

# devops (GCloud)
GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json
```

---

## 🌟 Kết luận

ClaudeKit Skills là một hệ thống mạnh mẽ giúp Claude Code Agent thực hiện các tác vụ phức tạp một cách có hệ thống và đáng tin cậy. Bằng cách sử dụng skills:

✅ **Tăng hiệu quả**: Tái sử dụng quy trình làm việc đã được tối ưu
✅ **Giảm sai sót**: Có guardrails và best practices sẵn
✅ **Dễ mở rộng**: Tạo skills mới cho domain riêng của bạn
✅ **Tiết kiệm context**: Progressive disclosure tải thông tin khi cần

Hãy bắt đầu với các skills có sẵn, sau đó tùy chỉnh hoặc tạo skills mới cho nhu cầu của bạn!

---

**Liên hệ & Hỗ trợ:**
- GitHub Issues: https://github.com/anthropics/claude-code/issues
- Commercial Package: https://claudekit.cc
- Blog: https://faafospecialist.substack.com/

**Chúc bạn làm việc hiệu quả với ClaudeKit Skills! 🚀**
