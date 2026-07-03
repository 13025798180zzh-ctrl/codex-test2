<script setup>
const profile = {
  name: '你的姓名',
  target: '目标岗位 / 目标方向',
  phone: '138-0000-0000',
  email: 'yourname@example.com',
  location: '城市',
  availability: '随时 / 一周内',
}

const strengths = [
  '具备岗位相关学习或实践背景，熟悉核心业务流程与常用工具。',
  '有项目、实习或课程实践经验，能够独立推进任务并及时复盘结果。',
  '沟通协作顺畅，执行力强，能快速理解需求并适应团队节奏。',
]

const education = {
  school: '学校名称',
  major: '专业名称',
  degree: '学历',
  time: '入学时间 - 毕业时间',
  details: [
    '主修课程：课程一、课程二、课程三、课程四。',
    '荣誉奖项：奖学金、竞赛奖项、优秀学生干部等。',
  ],
}

const internships = [
  {
    company: '公司名称',
    role: '岗位名称',
    time: '开始时间 - 结束时间',
    details: [
      '负责具体工作内容，完成资料整理、数据分析、客户沟通或运营支持等任务。',
      '参与项目或业务模块，使用相关工具提升工作效率或交付质量。',
      '协助团队推进日常工作，沉淀流程文档并积累岗位实践经验。',
    ],
  },
]

const projects = [
  {
    name: '项目名称',
    time: '项目时间',
    role: '项目成员 / 负责人',
    details: [
      '项目描述：围绕具体业务目标或课程任务，完成方案设计、执行与结果复盘。',
      '个人职责：负责调研、资料整理、功能实现、数据处理或汇报展示等工作。',
      '项目成果：形成可交付成果，并带来效率提升、质量优化、奖项或用户反馈。',
    ],
  },
]

const skills = [
  'Office / Excel',
  'PPT 汇报',
  '数据分析',
  '沟通协作',
  '英语四/六级',
  '相关职业证书',
]
</script>

<template>
  <main class="page">
    <header class="header">
      <div>
        <h1 class="name">{{ profile.name }}</h1>
        <p class="target">求职意向：{{ profile.target }}</p>
      </div>

      <div class="contact" aria-label="联系方式">
        <span>电话：{{ profile.phone }}</span>
        <span>邮箱：{{ profile.email }}</span>
        <span>所在地：{{ profile.location }}</span>
        <span>到岗时间：{{ profile.availability }}</span>
      </div>
    </header>

    <div class="content">
      <section class="section">
        <h2>个人优势</h2>
        <div>
          <ul>
            <li v-for="item in strengths" :key="item">{{ item }}</li>
          </ul>
        </div>
      </section>

      <section class="section">
        <h2>教育经历</h2>
        <div class="item">
          <h3>{{ education.school }} ｜ {{ education.major }} ｜ {{ education.degree }}</h3>
          <div class="meta">{{ education.time }}</div>
          <ul>
            <li v-for="item in education.details" :key="item">{{ item }}</li>
          </ul>
        </div>
      </section>

      <section class="section">
        <h2>实习经历</h2>
        <div v-for="item in internships" :key="item.company + item.role" class="item">
          <h3>{{ item.company }} ｜ {{ item.role }}</h3>
          <div class="meta">{{ item.time }}</div>
          <ul>
            <li v-for="detail in item.details" :key="detail">{{ detail }}</li>
          </ul>
        </div>
      </section>

      <section class="section">
        <h2>项目经历</h2>
        <div v-for="item in projects" :key="item.name" class="item">
          <h3>{{ item.name }}</h3>
          <div class="meta">{{ item.time }} ｜ 角色：{{ item.role }}</div>
          <ul>
            <li v-for="detail in item.details" :key="detail">{{ detail }}</li>
          </ul>
        </div>
      </section>

      <section class="section">
        <h2>技能证书</h2>
        <div>
          <div class="tags" aria-label="技能标签">
            <span v-for="skill in skills" :key="skill" class="tag">{{ skill }}</span>
          </div>
        </div>
      </section>

      <section class="section">
        <h2>自我评价</h2>
        <div>
          <p class="summary">
            本人做事认真负责，具备较强的学习能力、执行力和问题解决意识。能够主动沟通、积极配合团队完成目标，并在实践中持续提升专业能力。希望在目标岗位方向长期发展，为团队创造稳定、可衡量的价值。
          </p>
        </div>
      </section>
    </div>
  </main>
</template>
