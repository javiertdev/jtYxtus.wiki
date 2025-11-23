# Welcome to the jtYxtus Documentation!

[![@javiert.dev/yxtus](https://s6.imgcdn.dev/YKte7y.png)](https://github.com/javiertdev/jtYxtus)

jtYxtus is a plain text to HTML translator that makes writing content for blogs, projects, and websites easier. With an intuitive syntax similar to Markdown but with additional features, jtYxtus allows you to create rich content efficiently.

[![Documentation](https://s6.imgcdn.dev/YKtm38.png)](https://github.com/javiertdev/jtYxtus/wiki)
All set to write your ideas more efficiently? 🚀

Dive into the [**project Wiki**](https://github.com/javiertdev/jtYxtus/wiki). There awaits the complete guide, practical examples, and all the secrets to master **jtYxtus** like a true expert.

[![Installation](https://s6.imgcdn.dev/YKtgoS.png)](https://github.com/javiertdev/jtYxtus/wiki)
Getting started with **jtYxtus** is more than easy! You just need a package manager like npm, yarn, or pnpm. If you already have one installed, simply run one of the following commands in the root of your project:

```bash
npm install @javiert.dev/yxtus
```

```bash
yarn add @javiert.dev/yxtus
```

```bash
pnpm add @javiert.dev/yxtus
```

And you already have half the work done!

[![How to use it?](https://s6.imgcdn.dev/YKtHUi.png)](https://github.com/javiertdev/jtYxtus/wiki)

Here I show you a very simple example of how to convert your notes to HTML.

```typescript
import jtYxtus from '@javiert.dev/yxtus';

// Create an instance to pass some configurations.
// (You can name the instance whatever you want)
const jtYxtusInstance = new jtYxtus();

let text = '*this* /is/ a ~test~ _sample_';

let output = jtYxtusInstance.parse(text);

// ! Caution when doing innerHTML on the body, you'll delete everything else haha. Then adapt it to what you need.
document.body.innerHTML = output;
```

TAH DAH! Now you have your notes in HTML, you can give it the style and shape you want. Remember to check the [**documentation**](https://github.com/javiertdev/jtYxtus/wiki) for more details on each utility available in this interesting library.

[![Supported Elements](https://s6.imgcdn.dev/YKtoH0.png)](https://github.com/javiertdev/jtYxtus/wiki)

### Supported Elements

Check the table below to see all available elements with their links to individual documentation.

## ✨ Main Features

| Feature | Status | Documentation |
| :---: | :---: | --- |
| **Bold** | ✅ Implemented | [Bold](https://github.com/javiertdev/jtYxtus/wiki/Bold) |
| **Italic** | ✅ Implemented | [Italic](https://github.com/javiertdev/jtYxtus/wiki/Italic) |
| **Strike** | ✅ Implemented | [Strike](https://github.com/javiertdev/jtYxtus/wiki/Strike) |
| **Underline** | ✅ Implemented | [Underline](https://github.com/javiertdev/jtYxtus/wiki/Underline) |
| **Links** | ✅ Implemented | [Link](https://github.com/javiertdev/jtYxtus/wiki/Link) |
| **Headings** | ✅ Implemented | [Heading](https://github.com/javiertdev/jtYxtus/wiki/Heading) |
| **Line breaks** | ✅ Implemented | [Paragraph](https://github.com/javiertdev/jtYxtus/wiki/Paragraph) |
| **Paragraphs** | ✅ Implemented | [Paragraph](https://github.com/javiertdev/jtYxtus/wiki/Paragraph) |
| **Images** | ✅ Implemented | [Image](https://github.com/javiertdev/jtYxtus/wiki/Image) |
| **Videos** | ✅ Implemented | [Video](https://github.com/javiertdev/jtYxtus/wiki/Video) |
| **Audio** | ✅ Implemented | [Audio](https://github.com/javiertdev/jtYxtus/wiki/Audio) |
| **YouTube** | ✅ Implemented | [YouTube](https://github.com/javiertdev/jtYxtus/wiki/YouTube) |
| **Inline code** | ✅ Implemented | [InlineCode](https://github.com/javiertdev/jtYxtus/wiki/InlineCode) |
| **Code blocks** | ✅ Implemented | [CodeBlock](https://github.com/javiertdev/jtYxtus/wiki/CodeBlock) |
| **Tables** | ✅ Implemented | [Table](https://github.com/javiertdev/jtYxtus/wiki/Table) |
| **Iframes** | ✅ Implemented | [Iframe](https://github.com/javiertdev/jtYxtus/wiki/Iframe) |
| **Buttons** | ✅ Implemented | [Button](https://github.com/javiertdev/jtYxtus/wiki/Button) |
| **Horizontal lines** | ✅ Implemented | [Hr](https://github.com/javiertdev/jtYxtus/wiki/Hr) |
| **Blockquotes** | ✅ Implemented | [Blockquote](https://github.com/javiertdev/jtYxtus/wiki/Blockquote) |
| **Special blockquotes** | ✅ Implemented | [Blockquote](https://github.com/javiertdev/jtYxtus/wiki/Blockquote) |
| **Comments** | ✅ Implemented | [Comment](https://github.com/javiertdev/jtYxtus/wiki/Comment) |
| **Ordered lists** | ✅ Implemented | [OrderedList](https://github.com/javiertdev/jtYxtus/wiki/OrderedList) |
| **Unordered lists** | ✅ Implemented | [UnorderedList](https://github.com/javiertdev/jtYxtus/wiki/UnorderedList) |
| **Task lists** | ✅ Implemented | [TaskList](https://github.com/javiertdev/jtYxtus/wiki/TaskList) |
| **Abbreviations** | ✅ Implemented | [Abbreviation](https://github.com/javiertdev/jtYxtus/wiki/Abbreviation) |
| **Colors** | ✅ Implemented | [Color](https://github.com/javiertdev/jtYxtus/wiki/Color) |
| **Highlight** | ✅ Implemented | [Highlight](https://github.com/javiertdev/jtYxtus/wiki/Highlight) |
| **Icons** | ✅ Implemented | [Icon](https://github.com/javiertdev/jtYxtus/wiki/Icon) |
| **Text Align Center** | ✅ Implemented | [Alignment](https://github.com/javiertdev/jtYxtus/wiki/Alignment) |
| **Text Align Left** | ✅ Implemented | [Alignment](https://github.com/javiertdev/jtYxtus/wiki/Alignment) |
| **Text Align Right** | ✅ Implemented | [Alignment](https://github.com/javiertdev/jtYxtus/wiki/Alignment) |
| **cURL** | 📋 Planned | - |
| **Footnotes** | 📋 Planned | - |
| **Captys embed** | 📋 Planned | - |