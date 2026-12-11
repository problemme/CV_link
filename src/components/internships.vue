<template>
  <section class="internships">
    <h2 class="title">Internships</h2>

    <div class="timeline">
      <div 
        class= "timeline-item"
        v-for="(intern, index) in internships"
        :key="index"
        >
        <div class="card">
          <h3 class="company">{{ intern.company }}</h3>
          <div class="role">{{ intern.role }}</div>
          <div class="period">{{ intern.period }}</div>
          <ul class="details">
            <li v-for="(detail, i) in intern.details" :key="i">
                <span v-if="typeof detail === 'string'">{{ detail }}</span>
                <span v-else>
                  {{ detail.text }}
                  <a v-if="detail.link" :href="detail.link" target="_blank">{{ detail.linkText }}</a>
                </span>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const internships = [
    {
        company: 'TikTok',
        role: 'Ads Recommendation Infrastructure Engineer Intern',
        period: '03/2026 – 05/2026',
        details: [
            'Built a Java-based automated testing framework for an ad-mediation SDK, automating over 1k test cases and cutting manual regression testing by one week',
            'Redesigned negative-sampling strategies for Fountain sampling, improving Recall@50 by 21% (relative) over the uncorrected baseline and achieving an AUC of 0.72',
            'Built streaming (Kafka) and batch (Hudi) training-data pipelines for a multi-task live-stream ranking model'
        ]
    },
    {
        company: 'Xiaomi',
        role: 'Simulation Development Engineer Intern',
        period: '07/2025 – 09/2025',
        details: [
            'Built navigation evaluators from real-vehicle log data and a decision-making analysis system, achieving 80% accuracy on driving scenarios',
            'Developed the simulation evaluator’s Python back end and defined Protocol Buffers interfaces for front-end annotation and configuration'
        ]
    },
    {
        company: 'State Grid',
        role: 'Image Algorithm Engineer Intern',
        period: '07/2024 – 09/2024',
        details: [
            {
                text: 'Improved Tesseract-based OCR accuracy on grayscale invoice images by 12% through image preprocessing'
            },
            {
                text: 'Built a Selenium-based scraping pipeline that collected over 1k images to construct annotated training datasets, and a Streamlit web interface for OCR invoice recognition',
                link: 'https://github.com/problemme/-/blob/main/OCR_front_end',
                linkText: 'OCR_front_end'
            }
        ]
    }
]
</script>

<style scoped>
.internships {
  max-width: 1000px;
  margin: 30px auto 40px;
}

.title {
  text-align: center;
  font-size: 28px;
  font-weight: 600;
  margin-bottom: 20px;
}

.company{
  text-align: center;
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 20px;
}
.period {
  font-size: 0.85rem;
  color: #888;
  margin-top: 4px;
}

.timeline {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 20px;
  padding: 40px 0;
}

.timeline::before {
  content: '';
  position: absolute;
  top: 0;
  bottom: 0;
  left: 50%;
  width: 2px;
  background-color: #e0e0e0;
  transform: translateX(-75%);
}

.timeline-item {
    display:flex;
    position: relative;
    width: 95%;
    padding: 10px 20px;
}

.details {
  list-style-position: inside;   
  padding-left: 20px;
  margin: 8px 0 0;
  text-align: left;
}

.details li {
  text-align: left;
  line-height: 1.6;
  margin-bottom: 6px;
}
.card {
  width: 420px;
  margin: 20px 80px 10px;
  background: #fff;
  padding: 16px 20px;
  border-radius: 10px;
}
</style>
