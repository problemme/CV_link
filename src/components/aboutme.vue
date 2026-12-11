<template>
  <section id = "aboutme" class="aboutme">
    <h2 class="title">About Me</h2>
    <div class="about-layout">
      <p>
        I am a Master of Computer Science student at Emory University (09/2026 – 06/2028, expected),
        with an undergraduate background in Computational Mathematics from Jilin University.
        My industry experience spans ads recommendation infrastructure at TikTok, autonomous-driving
        simulation at Xiaomi, and OCR algorithms at State Grid.
        At Emory, my research focuses on real-time multimodal and physiological data — fusing VR scene state,
        gaze and hand tracking, and EEG cognitive load to model learner performance.
        I enjoy building machine learning systems end to end, from data pipelines to models.
      </p>
    </div>
    <!-- 技能与联系方式 -->
    <section class="info-bottom">
    <div class="info-block">
    <h3>Skills</h3>
    <p><strong>Languages:</strong> Python · C++ · Java</p>
    <p><strong>Systems &amp; Tools:</strong> Kafka · Protocol Buffers · Docker · FastAPI · Git · Linux · SQL</p>
    <p><strong>Machine Learning:</strong> PyTorch · Two-Tower Retrieval · Transformer · Mamba · LSTM/RNN · Kalman Filters · SLAM</p>
  </div>

  <div class="info-block">
    <h3>Contact</h3>
    <p><strong>Email:</strong>
      <a href="mailto:xinyuexia123@gmail.com">xinyuexia123@gmail.com</a>
    </p>
    <p><strong>GitHub:</strong>
      <a href="https://github.com/problemme" target="_blank">github.com/problemme</a>
    </p>
    <p><strong>LinkedIn:</strong>
      <a href="https://www.linkedin.com/in/xinyue-xia-68135b331" target="_blank">linkedin.com/in/xinyue-xia-68135b331</a>
    </p>
  </div>
</section>
  </section>
</template>

<style scoped>
.aboutme {
  max-width: 960px;
  margin: 0 auto;
  padding: 80px 24px;
}
.title {
/*只对正文居中*/
  text-align: center;
  margin-bottom: 32px;
}
.about-layout {
  text-align: left;
  line-height: 1.85;
  font-size: 1rem;
  color: #2c3e50;
}
.info-bottom {
  max-width: 960px;
  margin: 0 auto;
  padding: 48px 24px 80px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
}

.info-block h3 {
  font-size: 1rem;
  font-weight: 600;
  margin-bottom: 16px;
}

.info-block p {
  text-align: left;
  display: flex;
  align-items: flex-start;
  gap: 12px;
  margin: 8px 0;
  overflow-wrap: break-word;
}

.info-block strong {
  width: 140px;
  font-weight: 600;
  flex-shrink: 0;
}
</style>