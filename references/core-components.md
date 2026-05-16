---
name: components
description: Slidev 内置 Vue 组件
---

# 内置组件

## Arrow 箭头

```md
<Arrow x1="10" y1="20" x2="100" y2="200" />
```

属性：`x1`、`y1`、`x2`、`y2`、`width`（默认 2）、`color`（默认 currentColor）

## AutoFitText 自适应文字

```md
<AutoFitText :max="200" :min="100" modelValue="大标题" />
```

自动调整字号以适应容器。

## LightOrDark 明暗切换

```md
<LightOrDark>
  <template #light>浅色模式内容</template>
  <template #dark>深色模式内容</template>
</LightOrDark>
```

## Link 链接

```md
<Link to="5">跳转到第 5 页</Link>
<Link to="https://sli.dev">外部链接</Link>
```

## RenderWhen 条件渲染

```md
<RenderWhen context="slide">仅在幻灯片视图显示</RenderWhen>
<RenderWhen context="presenter">仅在演讲者视图显示</RenderWhen>
```

## SlidevVideo 视频

```md
<SlidevVideo autoplay controls>
  <source src="/video.mp4" type="video/mp4" />
</SlidevVideo>
```

支持 `v-click` 控制播放。

## Toc 目录

```md
<Toc />
<Toc :columns="2" maxDepth="2" />
```

自动生成幻灯片目录。

## Transform 变换

```md
<Transform :scale="0.5" :rotate="10">
  缩小并旋转的内容
</Transform>
```

## VDrag 拖拽

```md
<v-drag>
  可拖拽内容
</v-drag>
```

## PoweredBySlidev 标识

```md
<PoweredBySlidev />
```

显示 "Powered by Slidev" 标识。
