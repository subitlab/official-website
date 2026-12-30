<script setup lang="ts">
import Separator from "@/components/Separator.vue";

const responsibilityGroups = [
  {
    code: "THG",
    name: "技术与支持事业群",
    english: "Technology & Help Group",
    duties: [
      {title: "前端与后端开发", detail: "开发师生实际使用的网站界面，以及支撑账户、数据和服务的后端。"},
      {title: "3D 建模与 AI 开发", detail: "使用 Blender 制作三维模型，探索大语言模型在校园问答中的应用。"},
      {title: "运维与技术支持", detail: "协助维护校园信息化系统，响应师生遇到的技术问题。"},
    ],
  },
  {
    code: "PCG",
    name: "平台与内容事业群",
    english: "Platform & Content Group",
    duties: [
      {title: "需求与界面设计", detail: "整理师生需求、编写项目文档，并与 THG 合作设计和交付产品。"},
      {title: "平台运营与宣传", detail: "运营公众号和西楼屏幕，制作招新与活动宣传物料。"},
      {title: "活动与新生培训", detail: "策划校内外活动，协助新生熟悉校园信息化工具。"},
    ],
  },
] as const;

const handoffSteps = [
  {title: "收集问题", detail: "了解影响范围，判断是即时故障还是长期需求。"},
  {title: "拆解与分工", detail: "明确技术方案、沟通方式、负责人和交付时间。"},
  {title: "交付与复盘", detail: "发布结果、留下文档，把经验带进下一次项目。"},
] as const;
</script>

<template>
  <div id="about-top" class="about-page">
    <svg class="icon-defs" aria-hidden="true" xmlns="http://www.w3.org/2000/svg">
      <symbol id="about-arrow" viewBox="0 0 24 24"><path d="M4 12h15m-6-6 6 6-6 6"/></symbol>
      <symbol id="about-down" viewBox="0 0 24 24"><path d="M12 5v14m-5-5 5 5 5-5"/></symbol>
      <symbol id="about-cloud" viewBox="0 0 24 24"><path d="M6.5 18h11a4 4 0 0 0 .4-8 6.2 6.2 0 0 0-11.8 1.1A3.5 3.5 0 0 0 6.5 18Z"/></symbol>
      <symbol id="about-help" viewBox="0 0 24 24"><path d="M20.5 15a2 2 0 0 1-2 2H10l-5.5 4v-4h-1V5h17zM9.5 9c.4-1.6 4.4-1.6 4.4.4 0 1.3-1.8 1.6-1.8 2.8m0 1.9h.01"/></symbol>
      <symbol id="about-screen" viewBox="0 0 24 24"><path d="M3 4.5h18v12H3zm5 15h8m-4-3v3"/></symbol>
      <symbol id="about-book" viewBox="0 0 24 24"><path d="M12 6c-2-2-6-2-9-1v13c3-1 7-1 9 1 2-2 6-2 9-1V5c-3-1-7-1-9 1zm0 0v13"/></symbol>
    </svg>

    <section id="s2-1" class="hero" aria-labelledby="about-title">
      <div class="container">
        <div class="hero-grid">
          <div class="hero-copy">
            <p class="eyebrow">北大附中科学教育中心</p>
            <h1 id="about-title">关于 <span>SubIT</span></h1>
            <p class="hero-line">用技术解决校园里的实际问题</p>
            <p id="s2-1-1" class="hero-intro">
              SubIT 成立于 2018 年 12 月，是北大附中科学教育中心的中心社团。我们为师生提供信息化支持，也开发校园里用得上的软件和服务。
            </p>
            <div class="hero-actions">
              <a class="button" href="#s2-1-3">看我们在做什么 <svg class="icon" aria-hidden="true"><use href="#about-down"/></svg></a>
              <a class="text-link" href="#s2-1-2">了解社团历史 <svg class="icon" aria-hidden="true"><use href="#about-arrow"/></svg></a>
            </div>
          </div>
          <figure id="crew" class="hero-photo">
            <img src="/legacy/group-2025.jpg" width="1920" height="1279" fetchpriority="high" alt="SubIT 2025 届社员在校门前举着蓝色社团旗帜合影">
            <figcaption class="caption"><span>SubIT 2025 届社团合影</span><b>SUBIT / 2025</b></figcaption>
          </figure>
        </div>
        <nav class="chapter-bar" aria-label="页内目录">
          <a href="#s2-1-3"><b>01</b>我们在做什么<svg class="icon" aria-hidden="true"><use href="#about-down"/></svg></a>
          <a href="#s2-1-2"><b>02</b>我们的来路<svg class="icon" aria-hidden="true"><use href="#about-down"/></svg></a>
          <a href="#s2-1-5"><b>03</b>事业群与分工<svg class="icon" aria-hidden="true"><use href="#about-down"/></svg></a>
          <a href="#s2-1-4"><b>04</b>西楼活动室<svg class="icon" aria-hidden="true"><use href="#about-down"/></svg></a>
        </nav>
      </div>
    </section>

    <Separator color="#161616" background-color="#ffffff"/>

    <section id="s2-1-3" class="section work-section" aria-labelledby="work-title">
      <div class="container">
        <header class="section-heading">
          <div><p class="kicker">0x01 <i/> WHAT WE DO</p><h2 id="work-title">我们在做什么</h2></div>
          <p class="section-lede">从帮师生用好日常工具，到开发和维护校园系统，这四件事是 SubIT 的日常。</p>
        </header>
        <div class="service-grid">
          <article class="service-row"><svg class="icon" aria-hidden="true"><use href="#about-cloud"/></svg><div><h3>Office 365 系统运维</h3><p>协助处理账号、权限和协同工具的问题，维护校园云端服务。</p></div></article>
          <article class="service-row"><svg class="icon" aria-hidden="true"><use href="#about-help"/></svg><div><h3>技术答疑与故障响应</h3><p>面向全校师生答疑，协助排查和处理校园信息化系统的突发故障。</p></div></article>
          <article class="service-row"><svg class="icon" aria-hidden="true"><use href="#about-screen"/></svg><div><h3>西楼宣传屏幕运营</h3><p>负责内容排期、上线发布和设备维护，让校内通知与活动信息按时上屏。</p></div></article>
          <article class="service-row"><svg class="icon" aria-hidden="true"><use href="#about-book"/></svg><div><h3>新生信息化入学教育</h3><p>由社员设计和讲授课程，帮助新生掌握高中阶段常用的信息化工具。</p></div></article>
        </div>
        <RouterLink class="text-link service-link" to="/achievements">查看项目成就 <svg class="icon" aria-hidden="true"><use href="#about-arrow"/></svg></RouterLink>
      </div>
    </section>

    <Separator color="#ffffff" background-color="#161616"/>

    <section id="s2-1-2" class="section history-section" aria-labelledby="history-title">
      <div class="container history-grid">
        <div>
          <p class="kicker">0x02 <i/> OUR HISTORY</p>
          <h2 id="history-title">从一次招募开始</h2>
          <p class="section-lede history-lede">Office 365 在北大附中全面推开时，有同学先学会了这些工具，再去帮助身边的老师和同学。SubIT 就从第一次「大神之招募」开始。</p>
          <blockquote class="origin-quote">「以帮助全校师生解决 O365 使用困扰为初心。」</blockquote>
        </div>
        <ol class="timeline">
          <li><span class="when">2018.12</span><div><h3>SubIT 成立</h3><p>在旧博雅学院与孙玉磊老师的引导下，SubIT 正式创建。</p></div></li>
          <li><span class="when">成立初期</span><div><h3>学生为师生答疑</h3><p>社员从账号和常用工具入手，帮助师生解决使用问题。</p></div></li>
          <li><span class="when">后来</span><div><h3>从答疑走向校园项目</h3><p>社员把经验带进新生课程，开始运营宣传屏幕，也参与集团成员校的信息化建设。</p></div></li>
        </ol>
      </div>
    </section>

    <section id="s2-1-5" class="section teams-section" aria-labelledby="teams-title">
      <div class="container">
        <header class="section-heading teams-heading">
          <div><p class="kicker">0x03 <i/> OUR TEAMS</p><h2 id="teams-title">两个事业群，怎么分工</h2></div>
          <p class="section-lede">THG 负责技术研发和支持，PCG 负责项目设计、内容与运营。两组从梳理需求开始就一起工作。</p>
        </header>
        <div id="s2-2" class="group-grid">
          <article v-for="group in responsibilityGroups" :key="group.code" class="group">
            <span class="group-code">{{ group.code }}</span>
            <h3>{{ group.name }}</h3>
            <p class="group-english" lang="en">{{ group.english }}</p>
            <ul><li v-for="duty in group.duties" :key="duty.title"><strong>{{ duty.title }}</strong><p>{{ duty.detail }}</p></li></ul>
          </article>
        </div>
        <section class="handoff" aria-labelledby="handoff-title">
          <h3 id="handoff-title">我们怎么协作</h3>
          <ol class="handoff-steps">
            <li v-for="(step, index) in handoffSteps" :key="step.title"><b>0{{ index + 1 }}</b><div><strong>{{ step.title }}</strong><p>{{ step.detail }}</p></div></li>
          </ol>
        </section>
      </div>
    </section>

    <section id="s2-1-4" class="section west-section" aria-labelledby="west-title">
      <div class="container west-grid">
        <figure class="west-photo">
          <img src="/legacy/team-working.jpg" width="1920" height="1279" alt="SubIT 社员围在电脑前讨论项目" loading="lazy">
          <figcaption class="caption">SubIT 社员在电脑前讨论项目</figcaption>
        </figure>
        <div class="west-copy">
          <p class="kicker">0x04 <i/> WEST WING</p>
          <h2 id="west-title">在西楼，欢迎来串门</h2>
          <p class="section-lede">SubIT 在西楼有两层活动室。大家在这里讨论方案、组团学习、一起做项目，也会在课间过来歇一会儿。</p>
          <p class="west-quote">「快乐分锅，快乐干活！」</p>
        </div>
      </div>
    </section>

    <Separator color="#161616" background-color="#ffffff"/>

    <section id="s2-3" class="section join-section" aria-labelledby="join-title">
      <div class="container join-row">
        <div><h2 id="join-title">来 SubIT 一起做点事</h2><p class="section-lede">对编程、设计或内容运营感兴趣？欢迎和我们一起做校园里用得上的东西。</p></div>
        <div class="join-actions">
          <RouterLink class="button join-button" to="/join">加入我们 <svg class="icon" aria-hidden="true"><use href="#about-arrow"/></svg></RouterLink>
          <a class="text-link" href="mailto:contact@subit.org.cn">联系 SubIT</a>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped lang="scss">
.about-page { color: var(--text-primary); }
.icon-defs { position: absolute; width: 0; height: 0; overflow: hidden; }
.container { width: min(calc(100% - var(--page-gutter) * 2), var(--section-content-width)); margin: 0 auto; }
.icon { width: 20px; height: 20px; flex: none; fill: none; stroke: currentColor; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
.hero { padding: 64px 0 42px; }
.hero-grid { display: grid; grid-template-columns: minmax(0, .92fr) minmax(0, 1.08fr); align-items: center; gap: clamp(34px, 5.25vw, 76px); }
.eyebrow { display: flex; align-items: center; gap: 12px; color: var(--text-secondary); font-size: 14px; font-weight: 650; }
.eyebrow::before { width: 24px; height: 3px; flex: none; background: var(--brand-blue); content: ""; }
.hero h1 { margin: 17px 0 0; font-size: clamp(51px, 6.1vw, 86px); font-weight: 800; letter-spacing: -.055em; line-height: 1.08; }
.hero h1 span { color: var(--brand-blue); }
.hero-line { margin-top: 22px; font-size: clamp(21px, 2.1vw, 30px); font-weight: 750; letter-spacing: -.035em; line-height: 1.35; text-wrap: balance; }
.hero-intro { max-width: 30em; margin-top: 15px; color: var(--text-secondary); font-size: 16px; line-height: 1.85; }
.hero-actions, .join-actions { display: flex; align-items: center; flex-wrap: wrap; gap: 12px 24px; margin-top: 25px; }
.button, .text-link { display: inline-flex; min-height: 44px; align-items: center; justify-content: center; gap: 12px; font-size: 15px; font-weight: 700; text-decoration: none; }
.button { padding: 8px 17px; border: 1px solid transparent; background: #126cba; color: #fff; }
.button:hover { background: #0b5596; }
.text-link { color: #126cba; }
.text-link:hover { text-decoration: underline; text-underline-offset: 4px; }
.hero-photo img, .west-photo img { display: block; width: 100%; height: auto; background: var(--surface-subtle); }
.caption { display: flex; align-items: baseline; justify-content: space-between; flex-wrap: wrap; gap: 3px 16px; padding-top: 11px; color: var(--text-secondary); font-size: 13px; }
.caption b { font-family: "JetBrains Mono", monospace; font-size: 12px; font-weight: 600; }
.chapter-bar { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); margin-top: 39px; border-block: 1px solid #dce3eb; }
.chapter-bar a { display: flex; min-height: 50px; align-items: center; gap: 9px; padding: 12px 13px; border-inline-start: 1px solid #dce3eb; font-size: 14px; font-weight: 650; text-decoration: none; }
.chapter-bar a:first-child { border-inline-start: 0; }
.chapter-bar a:hover { background: var(--surface-subtle); color: #126cba; }
.chapter-bar a > b { color: #126cba; font-family: "JetBrains Mono", monospace; font-size: 12px; font-weight: 600; }
.chapter-bar .icon { width: 15px; height: 15px; margin-inline-start: auto; color: var(--text-secondary); }
.section { padding: 76px 0; }
.work-section { padding-top: 45px; background: var(--text-primary); color: #fff; }
.kicker { display: inline-flex; align-items: center; gap: 10px; color: #126cba; font-family: "JetBrains Mono", monospace; font-size: 13px; font-weight: 650; letter-spacing: .085em; }
.kicker i { width: 16px; height: 1px; background: currentColor; opacity: .72; }
.work-section .kicker { color: #8ac8ff; }
.section-heading { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, .66fr); align-items: end; gap: 20px 52px; margin-bottom: 33px; }
.section h2 { margin-top: 12px; font-size: clamp(31px, 4vw, 49px); font-weight: 780; letter-spacing: -.042em; line-height: 1.18; text-wrap: balance; }
.section-lede { max-width: 37em; color: var(--text-secondary); font-size: 15px; line-height: 1.8; }
.work-section .section-lede { color: #d4dce6; }
.service-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); border-block: 1px solid #393d43; }
.service-row { display: grid; grid-template-columns: 31px minmax(0, 1fr); align-items: start; gap: 16px; padding: 24px 24px 24px 0; }
.service-row:nth-child(even) { padding-inline: 25px 0; border-inline-start: 1px solid #393d43; }
.service-row:nth-child(n + 3) { border-top: 1px solid #393d43; }
.service-row > .icon { width: 28px; height: 28px; color: #8ac8ff; }
.service-row h3, .timeline h3, .group h3 { font-size: 21px; font-weight: 750; letter-spacing: -.02em; line-height: 1.35; }
.service-row p, .timeline p { margin-top: 7px; color: #d4dce6; font-size: 15px; line-height: 1.75; }
.service-link { margin-top: 12px; color: #8ac8ff; }
.history-grid { display: grid; grid-template-columns: minmax(0, .89fr) minmax(0, 1.11fr); gap: clamp(33px, 6vw, 86px); }
.history-grid h2 { max-width: 12em; }
.history-lede { margin-top: 18px; }
.origin-quote { margin-top: 22px; padding: 3px 0 3px 14px; border-inline-start: 3px solid var(--brand-blue); font-size: 17px; font-weight: 700; line-height: 1.65; }
.timeline { align-self: start; list-style: none; border-top: 1px solid #dce3eb; }
.timeline li { display: grid; grid-template-columns: 91px minmax(0, 1fr); gap: 15px; padding: 19px 0; border-bottom: 1px solid #dce3eb; }
.when { padding-top: 3px; color: #126cba; font-family: "JetBrains Mono", monospace; font-size: 14px; font-weight: 700; line-height: 1.5; }
.timeline h3 { color: var(--text-primary); }
.timeline p { color: var(--text-secondary); }
.teams-section { background: var(--surface-subtle); }
.group-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 20px; scroll-margin-top: 82px; }
.group { min-width: 0; padding: 24px 26px; border: 1px solid #dce3eb; background: #fff; }
.group-code { display: block; width: max-content; margin-bottom: 10px; color: #126cba; font-family: "JetBrains Mono", monospace; font-size: 30px; font-weight: 700; letter-spacing: -.035em; line-height: 1.1; }
.group-english { margin-top: 3px; color: var(--text-secondary); font-size: 13px; }
.group ul { margin-top: 13px; padding: 0; list-style: none; }
.group li { padding: 10px 0; border-top: 1px solid #dce3eb; }
.group li > strong { display: block; margin-bottom: 3px; font-size: 15px; }
.group li > p { color: var(--text-secondary); font-size: 14px; line-height: 1.65; }
.handoff { margin-top: 32px; }
.handoff > h3 { margin-bottom: 14px; font-size: 17px; font-weight: 750; }
.handoff-steps { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); border-top: 1px solid #dce3eb; list-style: none; }
.handoff-steps li { display: grid; grid-template-columns: 23px minmax(0, 1fr); gap: 9px; padding: 14px 15px 3px 0; }
.handoff-steps li:not(:first-child) { padding-inline-start: 15px; border-inline-start: 1px solid #dce3eb; }
.handoff-steps li > b { color: #126cba; font-family: "JetBrains Mono", monospace; font-size: 13px; line-height: 1.65; }
.handoff-steps li strong { display: block; margin-bottom: 3px; font-size: 15px; }
.handoff-steps li p { color: var(--text-secondary); font-size: 14px; line-height: 1.65; }
.west-grid { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, .82fr); align-items: center; gap: clamp(30px, 5.2vw, 75px); }
.west-quote { margin-top: 17px; color: #126cba; font-size: 16px; font-weight: 700; }
.join-section { background: var(--text-primary); color: #fff; }
.join-row { display: flex; align-items: end; justify-content: space-between; gap: 10px 28px; }
.join-row h2 { margin-top: 0; font-size: clamp(29px, 3.8vw, 42px); }
.join-row .section-lede { margin-top: 12px; color: #d4dce6; }
.join-actions { margin-top: 0; }
.join-button { border-color: #fff; background: transparent; }
.join-button:hover { background: #34373b; }
.join-actions > .text-link { color: #8ac8ff; }
@media (min-width: 1600px) and (min-aspect-ratio: 2/1) {
  .container { width: min(calc(100% - var(--page-gutter) * 2), var(--content-width)); }
}
@media (max-width: 850px) {
  .hero-grid { gap: 28px; }
  .section { padding: 61px 0; }
  .work-section { padding-top: 37px; }
}
@media (max-width: 760px) {
  .hero { padding-top: 51px; padding-bottom: 29px; }
  .hero-grid, .section-heading, .history-grid, .west-grid { grid-template-columns: minmax(0, 1fr); }
  .hero-grid { gap: 25px; }
  .hero-line { margin-top: 15px; text-wrap: initial; }
  .hero-intro { margin-top: 10px; }
  .hero-actions { gap: 8px 18px; margin-top: 17px; }
  .chapter-bar { grid-template-columns: repeat(2, minmax(0, 1fr)); margin-top: 24px; }
  .chapter-bar a { gap: 5px; padding-inline: 6px; }
  .chapter-bar a:nth-child(odd) { border-inline-start: 0; }
  .chapter-bar a:nth-child(n + 3) { border-top: 1px solid #dce3eb; }
  .chapter-bar .icon { width: 12px; height: 12px; }
  .section { padding: 48px 0; }
  .work-section { padding-top: 33px; }
  .section-heading { gap: 11px; margin-bottom: 20px; }
  .section-heading h2 { text-wrap: initial; }
  .service-grid, .group-grid, .handoff-steps { grid-template-columns: minmax(0, 1fr); }
  .service-row { gap: 10px; padding: 17px 0; }
  .service-row:nth-child(even) { padding-inline: 0; border-inline-start: 0; }
  .service-row + .service-row { border-top: 1px solid #393d43; }
  .service-row h3, .timeline h3, .group h3 { font-size: 19px; }
  .history-grid, .west-grid { gap: 26px; }
  .history-grid h2 { max-width: none; }
  .group { padding: 20px; }
  .handoff-steps li:not(:first-child) { padding-inline-start: 0; border-inline-start: 0; }
  .timeline li { grid-template-columns: 76px minmax(0, 1fr); gap: 10px; }
  .west-photo { order: 1; }
  .join-row { align-items: flex-start; flex-direction: column; }
  .join-actions { flex-wrap: wrap; }
}
@media print {
  .section, .hero { padding-top: 25px; padding-bottom: 25px; }
}
</style>
