<template>
  <section class="research">
    <h2 class="title">Research & Projects</h2>

    <div class="research-grid">
      <div
        class="research-card"
        v-for="(item, index) in research"
        :key="index"
      >
        <h3 class="research-title">{{item.title}}</h3>
        <div class="research-affiliation">{{ item.affiliation }}</div>
        <p class="research-desc">{{item.desc}}</p>

        <ul class="research-details">
          <li v-for="(d, i) in item.details" :key="i">
            {{d}}
          </li>
        </ul>

        <a
          v-if="item.link"
          :href="item.link"
          target="_blank"
          class="research-link"
        >
          {{ item.linkText }}
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>

  const research = [
  {
    title: 'Real-time Multimodal Data Fusion for Learner Modeling',
    affiliation: 'Emory University · IMMersed Lab · Research Assistant · Present',
    desc: 'Fusing VR scene, behavioral and EEG signals to analyze learner performance.',
    details: [
      'Built a 91 Hz real-time data bridge fusing Unity scene state, instructor state, gaze and hand tracking, and object information with EEG cognitive load into a unified input for a motion agent',
      'Trained a LightGBM motion agent on the fused features for learner performance analysis, and ran auxiliary MLP experiments to validate the model and feature design'
    ]
  },
  {
    title: 'Multi-device Physiological Data Platform',
    affiliation: 'Emory University · PhysioLabXR · Collaborator · Present',
    desc: 'Collecting and analyzing physiological signals from consumer and research devices.',
    details: [
      'Built a multi-device physiological data platform with phone motion, Apple Watch, Oura Ring and EEG as signal inputs, analyzed with the Qwen API'
    ],
    link: 'https://github.com/PhysioLabXR',
    linkText: 'PhysioLabXR'
  },
  {
    title: 'Human Pose Prediction with Kalman Filters & SSMs',
    affiliation: 'Jilin University · Undergraduate Thesis · 02/2025 – 06/2025',
    desc: 'Sensor fusion and state-space modeling for 3D human pose estimation.',
    details: [
      'Rebuilt the EgoLocate 3D human-pose estimation pipeline on SLAM and validated its perception module on visual-inertial (IMU + camera) inputs',
      'Replaced the final RNN layer with a Mamba state-space layer and designed comparative experiments across visual-inertial input configurations to evaluate robustness'
    ]
  }
]
</script>

<style scoped>
.research-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
  margin-top: 32px;
}

.research-card {
  background: #fff;
  border-radius: 14px;
  padding: 20px;
  box-shadow: 0 8px 24px rgba(0,0,0,0.06);
}

.research-title {
  font-size: 1.05rem;
  font-weight: 600;
}

.research-affiliation {
  font-size: 0.85rem;
  color: #666;
  margin-bottom: 8px;
}

.research-desc {
  font-size: 0.9rem;
  margin-bottom: 10px;
}

.research-details {
  max-width: 520px;
  margin: 12px auto 0;
  padding-left: 0;
  /*圆点变成正文一部分*/
  list-style-position: inside;
  font-size: 0.88rem;
  line-height: 1.6;
}

.research-details li {
/*控制文字起始位置*/
  padding-left: 50px;
  text-align: left;
  line-height: 1.6;
  font-size: 0.9rem;
}

.research-link {
  display: inline-block;
  margin-top: 10px;
  color: #1a73e8;
  text-decoration: none;
}
</style>