---
title: Forge 锻造
tagline: 家庭自用健身 App——动作库 + 训练计划 + AI 编排 + 今日打卡
description: 家庭自用健身 App：84 个动作库配 B 站教学视频，训练计划按天分化，DeepSeek 从动作库 AI 编排训练计划，另有今日打卡、训练日历与体重趋势。
status: 已投入使用
tech: [Go, Gin, GORM, MySQL, uni-app, Vue 3, TypeScript, Pinia, DeepSeek]
github: https://github.com/leo-yuxiangchao/forge
url: https://forge.xcyu.work
updated: '2026-12-01'
order: 4
---

## 解决什么

健身 App 要么太重、要么全家桶广告。Forge 只装下家里真正用的东西：一套按部位 / 器械 / 目标筛的动作库，一份按周天分化的训练计划，今天该练什么、练没练完、体重怎么走，一屏看完。

## 怎么用

- **动作库**：84 个动作覆盖胸 / 背 / 肩 / 手臂 / 腹 / 腿臀 / 全身减脂 / 拉伸放松，83 个配 B 站教学视频；详情页给组次建议与动作要点，可收藏、加入今日或加入计划。
- **训练计划**：3 套内置模板一键采用，或自建计划（训练日圆点编辑、动作分组排序），支持周一推 / 周三拉 / 周五腿的分化安排。
- **AI 编排**：填目标、器械、每周天数和伤病备注，DeepSeek 从动作库里挑动作按天分化生成计划，预览确认后采用；限流 5 次 / 人 / 天，无 API Key 时功能自动禁用。
- **训练闭环**：启用计划命中当天自动出今日清单，打勾联动完成度面板；月历回看哪天练了什么，体重记录带 30 天趋势曲线。

## 技术

Go + Gin + GORM + MySQL（golang-migrate 嵌入，启动自动跑迁移）；AI 编排接 DeepSeek，走进程内调用 + 超时与限流控制。前端 uni-app（Vue 3 + TypeScript + Pinia），H5 优先，薄荷 / 抹茶 / 氧气 / 晨白 / 夜跑五套主题。CI/CD 自动部署，nginx 独立站点对外服务。
