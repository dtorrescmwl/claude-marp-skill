# Marp Code Blocks and Syntax Highlighting

> Fenced code blocks, Highlight.js customization, language support.
> Load this file for technical/engineering decks with code samples.

---

## Fenced Code Blocks

Marp uses **Highlight.js** (not Prism) for syntax highlighting.
The color theme follows GitHub Gist style:

````markdown
```python
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

for i in range(10):
    print(fibonacci(i))
```
````

````markdown
```javascript
const fetchData = async (url) => {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
};
```
````

````markdown
```sql
SELECT
    c.name,
    COUNT(o.id) AS order_count,
    SUM(o.total_amount) AS revenue
FROM customers c
JOIN orders o ON o.customer_id = c.id
WHERE o.created_at >= '2026-01-01'
GROUP BY c.name
ORDER BY revenue DESC
LIMIT 10;
```
````

## Auto-Scaling for Code

Built-in themes automatically shrink long code blocks horizontally to fit the
slide. No special syntax needed. This works because the theme metadata includes
`@auto-scaling code`.

## Inline Code

```markdown
Use `git rebase -i HEAD~3` to squash commits.

The `--allow-local-files` flag enables local file access.
```

## Customizing Code Block Colors

Override Highlight.js colors via `<style>`:

```html
<style>
pre {
  background: #1e1e2e;
  border-radius: 8px;
  padding: 16px;
}
code {
  color: #cdd6f4;
  font-family: 'Fira Code', monospace;
  font-size: 0.85em;
}
pre .hljs-keyword { color: #cba6f7; }
pre .hljs-string { color: #a6e3a1; }
pre .hljs-comment { color: #6c7086; font-style: italic; }
pre .hljs-number { color: #fab387; }
pre .hljs-function { color: #89b4fa; }
</style>
```

Note: Use `pre .hljs-*` selectors (specificity 0-1-1 or higher) to override
the built-in Highlight.js styles.

## Supported Languages

Highlight.js supports 190+ languages. Common ones:
`javascript`, `typescript`, `python`, `java`, `go`, `rust`, `c`, `cpp`,
`csharp`, `ruby`, `php`, `sql`, `bash`, `shell`, `yaml`, `json`, `xml`,
`html`, `css`, `markdown`, `diff`, `dockerfile`, `powershell`.
