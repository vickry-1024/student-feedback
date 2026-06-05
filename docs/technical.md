# 技术规范 - 学生课堂反馈生成工具

## 技术栈

| 层级 | 技术 | 版本要求 |
|------|------|----------|
| 结构 | HTML5 | 现代浏览器 |
| 样式 | CSS3（Grid + Flexbox + 变量） | 现代浏览器 |
| 逻辑 | 原生 JavaScript（ES6+） | 现代浏览器 |
| AI | DeepSeek API（OpenAI 兼容） | - |
| 存储 | localStorage | 浏览器原生 |
| 依赖 | 无外部依赖 | - |

## API 调用规范

### DeepSeek API
```
POST https://api.deepseek.com/chat/completions
Authorization: Bearer {API_KEY}
Content-Type: application/json

{
  "model": "deepseek-chat",
  "messages": [
    { "role": "system", "content": "系统提示词" },
    { "role": "user", "content": "用户输入内容" }
  ],
  "temperature": 0.7,
  "max_tokens": 1000
}
```

### 调用模块设计
```javascript
// API 调用统一入口
async function callDeepSeek(systemPrompt, userPrompt, options = {}) {
  const apiKey = localStorage.getItem('deepseek_api_key');
  const response = await fetch('https://api.deepseek.com/chat/completions', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${apiKey}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      model: 'deepseek-chat',
      messages: [
        { role: 'system', content: systemPrompt },
        { role: 'user', content: userPrompt }
      ],
      temperature: options.temperature || 0.7,
      max_tokens: options.maxTokens || 1000
    })
  });
  if (!response.ok) throw new Error(`API 调用失败: ${response.status}`);
  const data = await response.json();
  return data.choices[0].message.content;
}
```

## 数据存储规范

### localStorage Key 设计

| Key | 内容 | 类型 |
|-----|------|------|
| `deepseek_api_key` | API Key | string |
| `feedback_history` | 历史反馈记录 | JSON Array |
| `feedback_templates` | 保存的模板 | JSON Array |
| `custom_tags_positive` | 自定义优点标签 | JSON Array |
| `custom_tags_negative` | 自定义缺点标签 | JSON Array |
| `custom_tags_improvement` | 自定义改进标签 | JSON Array |
| `form_memory` | 表单记忆（年级、科目等） | JSON Object |

### 数据结构

```javascript
// 历史反馈记录
{
  id: "uuid",
  studentName: "张三",
  gender: "男",
  grade: "三年级",
  subject: "数学",
  date: "2026-06-05",
  classType: "补课", // or "托管辅导"
  positives: ["积极发言", "作业完成好"],
  negatives: ["走神分心"],
  notes: "课堂真实记录...",
  homework: "作业内容...",
  focusPoints: "下节课关注点...",
  materials: "需带书籍...",
  improvements: ["计算能力"],
  greeting: "亲切问候",
  tone: "鼓励为主",
  wordCount: "适中",
  roughNotes: "大白话输入...",
  polishedNotes: "润色后内容...",
  generatedFeedback: "AI 生成的完整反馈...",
  parentSuggestions: "家长建议...",
  createdAt: "2026-06-05T10:30:00"
}

// 模板
{
  id: "uuid",
  name: "数学课标准模板",
  data: { /* 同上方结构，不含生成结果 */ },
  createdAt: "2026-06-05T10:30:00"
}
```

## 兼容性要求
- Chrome 90+
- Edge 90+
- Safari 14+
- 移动端 Chrome/Safari
