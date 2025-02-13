在better-react-dom里面,大致有两类dom组件:fdom/fsvg、dom/svg

比如
```ts
dom.div({
  className: "count",
  style: {
    color: 'red',
    '--var1': 9
  },
  'aria-checked': true,
  'data-mode': 'abc',
  about: 'me'
}).render(() => {
  dom.span().renderText`abc`
  dom.div().renderHtml`<div/>`
})

fdom.div({
  className: 'count',
  s_color: 'red',
  css_var1: 9,
  aria_checked: true,
  data_mode: 'abc',
  a_about: 'me',
  children() {
    fdom.span({
      childrenType: "text",
      children: "abc"
    })
    fdom.div({
      childrenType: "html",
      children: "<div/>"
    })
  }
})

```
如上,fdom/fsvg的目的是为了使参数扁平化,减少如style这嵌套,及key的引号包裹.

你可以轻松从上面的示例找出二者的映射关系.