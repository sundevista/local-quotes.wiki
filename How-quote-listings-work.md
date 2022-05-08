[First issue](https://github.com/ka1tzyu/local-quotes/issues/8) in my own repository refers to quote listing understanding. So I decided to write complete guide how it works.

## ❔ What is quote listing?
It's s way to organize your own quotes with a special syntax. You just write author's name and starting to write your quotes, line by line. Every empty line or character that doesn't match any pattern (author or quote) will break the quote series an stop searching quotes, until next author match appears.

## ⭕ Requirements
If you create quote listing, you need to know note and syntax requirements:
1. Note must have the `quotes` (can be changed in settings) tag in it content or YAML frontmatter
2. Author's line must be surrounded by `:::` (see [example](#example))
3. Quote's line starts with `-` or `1.` (not only 1, any digit 😄), just use markdown's ordered or unordered lists

## 🔗 Example
<img src="https://i.imgur.com/WPx7xZv.png" alt="example" width="50%"/> 

## 👨🏻‍💻 Code reference
Code may be outdated, but logic doesn't changing. If you want to complete code reference - discovery repository, plugin is open source, at all.

**consts.ts**
```typescript
export const author_regexp = /:::.+:::/gm;
export const quote_regexp = /(- .+)|(\d. .+)/gm;
```

**quote.ts**
```typescript
export async function updateQuotesVault(plugin: LocalQuotes, files: TFile[]): Promise<void> {
    plugin.quoteVault = [];

    let current_author;

    for (let file of files) {
        current_author = '';

        for (let line of (await plugin.app.vault.cachedRead(file)).split('\n')) {
            if (current_author && line.match(quote_regexp) && line.length >= plugin.settings.minimalQuoteLength) {
                // Quote case
                await uploadQuote(plugin, current_author, line.slice(2))
            } else if (line.match(author_regexp)) {
                // Author case
                current_author = line.split(':::')[1]
            } else {
                // Empty line or other string (author reset case)
                current_author = '';
            }
        }
    }
}
```