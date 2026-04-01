

# DSL

## 支持增量更新 - a2ui

## 流式渲染 - a2ui,json-renderer

## 数据和UI分离 - a2ui,json-renderer

## 支持Actions派发

## 支持局部状态

## ？修改语法提效 - openui


# CodeGen

## 数据预处理

生成adapter代码（数据转换逻辑），让输入数据符合dsl接口

## 组件自由生成 

Code Gen 路线最适合用来覆盖 DSL 表达不了的场景（复杂数据可视化、交互式模拟、高度定制化布局）。两者互补，用 DSL 做"快速、原生风格"的常规 UI，Code Gen 做"无限定制化"的特殊场景 UI。

### 路线1： 生成完整组件 jsx + tailwind + React组件资产（EviewUI）



# 页面级布局

## 生成  Row + Col DSL