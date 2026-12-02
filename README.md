# Claude Dev Team Kit

ชุด multi-agent workflow สำหรับ Claude Code: agent 11 ตัว, slash command 8 คำสั่ง, กฎทีม 1 ไฟล์ และนโยบายบริษัท (Claude ไม่ push GitLab, ไม่เขียนลง UAT, สิทธิ์จำกัดเฉพาะโปรเจกต์)

## มีอะไรบ้าง

| Path | คืออะไร |
|---|---|
| `.claude/rules/dev-team.md` | กฎทีม โหลดอัตโนมัติทุก session |
| `.claude/agents/` | plan, arch, qaplan, sec, debug, dev, review, tester, devops, research, doc |
| `.claude/commands/` | adopt, kickoff, feature, implement, qa, check, deploy, bugfix |
| `.claude/dev-team/templates/` | PROJECT.md, ticket register, ticket card, `CLAUDE.md` template และตัวอย่าง, `settings.json`, `managed-settings.json` |
| `.claude/dev-team/README.md` | รายละเอียด kit (ติดตั้ง, การบังคับใช้, การปิด) |
| `.claude/dev-team/CLAUDE-MD-GUIDE.md` | คู่มือเขียน `CLAUDE.md` สำหรับ Dev |
| `docs/guide/dev-guide-book.html` | Dev Guide Book: วิธีใช้ Claude ให้ได้ผล (เปิดด้วย browser) |

## ติดตั้งลงโปรเจกต์

คัดลอกโฟลเดอร์ `.claude` ไปที่ root ของโปรเจกต์ **โดยไม่ทับไฟล์เดิม**

```bash
git clone --depth 1 https://github.com/juckkarintdid-git/claude-dev-team.git /tmp/claude-dev-team
cp -rn /tmp/claude-dev-team/.claude /path/to/project/
```

`-n` ข้ามไฟล์ที่มีอยู่แล้ว บน Windows ให้รันใน Git Bash หรือ WSL

จากนั้นเปิด Claude Code ที่ root ของโปรเจกต์ แล้วรัน

- โปรเจกต์ที่มีอยู่แล้ว: `/adopt`
- โปรเจกต์ใหม่: `/kickoff <ชื่อ> <คำอธิบาย>`

## อัปเกรด kit ในโปรเจกต์ที่ติดตั้งแล้ว

`cp -rn` จะไม่ทับไฟล์ของ kit รุ่นเก่า ให้คัดลอกทับเฉพาะไฟล์ของ kit (ไฟล์ที่มี `dev-team-kit` อยู่ในเนื้อหา, `.claude/rules/dev-team.md` และ `.claude/dev-team/templates/`) ห้ามทับ `.claude/dev-team/PROJECT.md` และ `.claude/settings.json` ของโปรเจกต์

## การแก้ไข kit

แก้ผ่าน branch และ pull request เพราะทุกโปรเจกต์ที่ติดตั้ง kit ได้รับผลจากการเปลี่ยนแปลง
