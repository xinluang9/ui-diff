# zcode-skills

我个人的 ZCode 自定义 skills，跨电脑同步用。

## 包含的 skills

| Skill | 用途 |
|---|---|
| `bug-fix` | 快速定位 bug → 用户确认 → 再给修复方案（禁止乱改代码） |
| `ui-diff` | 实现页面 vs UI 设计稿逐项对比，产出差异清单并循环修复 |

## 安装到新电脑

前提：装好 [ZCode](https://zcode.ai)（或兼容 `.agents/skills` 约定的工具）和 git。

```bash
git clone git@github.com:xinluang9/zcode-skills.git ~/zcode-skills
mkdir -p ~/.agents/skills
cp -R ~/zcode-skills/bug-fix ~/zcode-skills/ui-diff ~/.agents/skills/
```

用 HTTPS 克隆也可以：

```bash
git clone https://github.com/xinluang9/zcode-skills.git ~/zcode-skills
```

装完后**新开一个对话**才会生效（skill 是会话启动时发现的）。

验证：在 ZCode 里问一句"帮我看看这个报错"，如果触发了"定位 → 确认 → 修复"的流程，就说明 bug-fix 生效了。

## 更新

改 skill 后：

```bash
cp ~/.agents/skills/bug-fix/SKILL.md ~/zcode-skills/bug-fix/SKILL.md
cd ~/zcode-skills && git add -A && git commit -m "update" && git push
```

其他电脑上 `git pull` 再复制一遍即可。
