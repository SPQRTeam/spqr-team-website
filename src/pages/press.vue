<template>
  <!-- TV stage -->
  <section v-if="tvVideos.length > 0 && selectedVideo" class="tv-stage video-section">
    <div class="tv-inner">
      <header class="tv-head">
        <div>
          <div class="tv-eyebrow">Press</div>
          <h1 class="tv-title">In televisione</h1>
        </div>
        <div class="tv-count">{{ tvVideos.length }} servizi · {{ tvRange }}</div>
      </header>

      <div class="tv-main">
        <div class="tv-player">
          <video
            :key="selectedVideo.path"
            ref="videoPlayer"
            class="tv-video"
            controls
            controlsList="nodownload"
            :poster="selectedVideo.poster"
            preload="metadata"
            :src="selectedVideo.path"
            @loadedmetadata="handleVideoLoad"
          >
            Your browser does not support the video tag.
          </video>
        </div>

        <div class="tv-info">
          <span class="tv-badge">In riproduzione</span>
          <h2 class="tv-name">{{ selectedVideo.source }}</h2>
          <div class="tv-meta">
            <span>{{ selectedVideo.date }}</span>
            <span aria-hidden="true">·</span>
            <span>{{ selectedVideo.event }}</span>
            <template v-if="videoDuration">
              <span aria-hidden="true">·</span>
              <span>{{ videoDuration }}</span>
            </template>
          </div>
          <div class="tv-actions">
            <v-btn
              v-if="selectedVideo.minute > 0 || selectedVideo.second > 0"
              class="skip-button"
              color="#822433"
              variant="elevated"
              @click="skipToTimestamp"
            >
              <v-icon left>mdi-skip-forward</v-icon>
              Skip to {{ formatTime(selectedVideo.minute, selectedVideo.second) }}
            </v-btn>
            <v-btn
              class="fullscreen-button"
              color="#822433"
              variant="outlined"
              @click="goFullscreen"
            >
              <v-icon left>mdi-fullscreen</v-icon>
              Schermo intero
            </v-btn>
          </div>
        </div>
      </div>

      <div class="tv-list-label">Tutti i servizi</div>
      <div class="tv-strip">
        <button
          v-for="video in tvVideos"
          :key="video.name"
          class="tv-card"
          :class="{ active: selectedVideo && selectedVideo.path === video.path }"
          type="button"
          @click="selectVideo(video)"
        >
          <img
            :alt="`${video.source} preview`"
            class="tv-card-thumb"
            decoding="async"
            height="126"
            loading="lazy"
            :src="video.thumb"
            width="224"
            @error="handleImageError"
          >
          <span class="tv-card-body">
            <span class="tv-card-source">{{ video.source }}</span>
            <span class="tv-card-date">{{ video.date }}</span>
          </span>
        </button>
      </div>
    </div>
    <a
      aria-label="Scroll to articles"
      class="tv-scroll"
      href="#news"
      @click.prevent="scrollToNews"
    >
      <v-icon size="40">mdi-chevron-down</v-icon>
    </a>
  </section>

  <!-- News -->
  <section id="news" class="news">
    <div class="news-inner">
      <div v-for="group in yearGroups" :key="group.year" class="year-section">
        <div class="year-head">
          <h2 class="year-title">{{ group.year }}</h2>
          <div class="year-count">{{ group.count }} {{ group.count === 1 ? 'articolo' : 'articoli' }}</div>
        </div>

        <a
          v-if="group.featured"
          class="feature"
          :href="group.featured.link"
          rel="noopener"
          target="_blank"
        >
          <div class="feature-media">
            <span class="news-fallback">{{ group.featured.source }}</span>
            <img
              :alt="`${group.featured.source} preview`"
              class="news-img"
              decoding="async"
              :src="group.featured.preview"
              @error="handleImageError"
            >
          </div>
          <div class="feature-body">
            <div class="news-source">{{ group.featured.source }} · {{ group.featured.date }}</div>
            <h3 v-if="group.featured.title" class="feature-title">{{ group.featured.title }}</h3>
            <div class="news-cta">
              Leggi l'articolo
              <v-icon size="18">mdi-open-in-new</v-icon>
            </div>
          </div>
        </a>

        <div class="news-grid">
          <a
            v-for="(article, index) in group.items"
            :key="index"
            class="news-card"
            :href="article.link"
            rel="noopener"
            target="_blank"
          >
            <div class="news-media">
              <span class="news-fallback">{{ article.source }}</span>
              <img
                :alt="`${article.source} preview`"
                class="news-img"
                decoding="async"
                loading="lazy"
                :src="article.preview"
                @error="handleImageError"
              >
            </div>
            <div class="news-card-body">
              <div class="news-source">{{ article.source }}</div>
              <div class="news-date">{{ article.date }}</div>
              <v-icon class="news-icon" size="18">mdi-open-in-new</v-icon>
            </div>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
  import { computed, onMounted, ref } from 'vue'
  import { useRoute } from 'vue-router'
  import { useSeo } from '@/composables/useSeo'

  const route = useRoute()

  // SEO Configuration
  useSeo({
    title: 'Press & Media - SPQR Team | News and Coverage',
    description: 'SPQR Team in the media: TV appearances, news articles, press coverage about our RoboCup achievements and robotics research at Sapienza University.',
    path: '/press/',
    canonical: 'https://spqr.diag.uniroma1.it/press/',
    ogTitle: 'Press & Media - SPQR Team',
    ogDescription: 'Media coverage and news about SPQR Team robotics research.',
    ogUrl: 'https://spqr.diag.uniroma1.it/press/',
    ogImage: 'https://spqr.diag.uniroma1.it/assets/home/cover.jpg',
    twitterTitle: 'Press & Media - SPQR Team',
    twitterDescription: 'Media coverage and news about SPQR Team robotics research.',
    twitterUrl: 'https://spqr.diag.uniroma1.it/press/',
    twitterImage: 'https://spqr.diag.uniroma1.it/assets/home/cover.jpg',
  })

  const assetBase = `${import.meta.env.BASE_URL}assets/press/`

  // TV Videos
  const tvVideos = ref([])

  // Video player reference
  const videoPlayer = ref(null)

  // Selected video state
  const selectedVideo = ref(null)

  // Duration of the selected video, formatted m:ss
  const videoDuration = ref('')

  function parseDate (str) {
    // DD/MM/YYYY -> Date
    return new Date(str.split('/').reverse().join('-'))
  }

  const monthFormatter = new Intl.DateTimeFormat('it-IT', { month: 'long', year: 'numeric' })

  const tvRange = computed(() => {
    if (tvVideos.value.length === 0) return ''
    // List is sorted newest first
    const newest = parseDate(tvVideos.value[0].date)
    const oldest = parseDate(tvVideos.value.at(-1).date)
    return `da ${monthFormatter.format(oldest)} a ${monthFormatter.format(newest)}`
  })

  // Load TV videos from JSON
  async function loadTVVideos () {
    try {
      const response = await fetch(assetBase + 'tv.json')
      const data = await response.json()

      const videos = data.map(video => ({
        date: video.date,
        event: video.event,
        source: video.source,
        name: video.name,
        minute: video.minute || 0,
        second: video.second || 0,
        path: `${assetBase}${video.name}.mp4`,
        thumb: `${assetBase}thumbs/${video.name}.jpg`,
        poster: `${assetBase}posters/${video.name}.jpg`,
      }))

      // Sort by date (newest first)
      tvVideos.value = videos.sort((a, b) => parseDate(b.date) - parseDate(a.date))

      // Check if there's a video query parameter
      const videoName = route.query.video
      if (videoName) {
        const foundVideo = tvVideos.value.find(v => v.name === videoName)
        if (foundVideo) {
          selectedVideo.value = foundVideo
          // Scroll to video section after a short delay
          setTimeout(() => {
            const videoSection = document.querySelector('.video-section')
            if (videoSection) {
              videoSection.scrollIntoView({ behavior: 'smooth', block: 'start' })
            }
          }, 300)
        } else if (tvVideos.value.length > 0) {
          selectedVideo.value = tvVideos.value[0]
        }
      } else if (tvVideos.value.length > 0) {
        // Initialize selected video with the first one if no query param
        selectedVideo.value = tvVideos.value[0]
      }
    } catch (error) {
      console.error('Error loading TV videos:', error)
    }
  }

  // Select a video
  function selectVideo (video) {
    videoDuration.value = ''
    selectedVideo.value = video
  }

  // Skip to timestamp
  function skipToTimestamp () {
    if (videoPlayer.value && selectedVideo.value) {
      const totalSeconds = selectedVideo.value.minute * 60 + selectedVideo.value.second
      videoPlayer.value.currentTime = totalSeconds
      videoPlayer.value.play()
    }
  }

  function scrollToNews () {
    document.querySelector('#news')?.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }

  function goFullscreen () {
    const el = videoPlayer.value
    if (el && el.requestFullscreen) {
      el.requestFullscreen()
    }
  }

  // Format time for display
  function formatTime (minute, second) {
    const mm = String(minute).padStart(2, '0')
    const ss = String(second).padStart(2, '0')
    return `${mm}:${ss}`
  }

  // Read the duration once the metadata is available
  function handleVideoLoad () {
    const d = videoPlayer.value?.duration
    if (Number.isFinite(d)) {
      const total = Math.round(d)
      videoDuration.value = `${Math.floor(total / 60)}:${String(total % 60).padStart(2, '0')}`
    }
  }

  const pressArticles = ref([])

  // Articles grouped by year, newest year first. The newest year opens with a
  // featured article (the first one that has a local image).
  const yearGroups = computed(() => {
    const grouped = {}
    for (const article of pressArticles.value) {
      if (!grouped[article.year]) {
        grouped[article.year] = []
      }
      grouped[article.year].push(article)
    }
    const years = Object.keys(grouped).sort((a, b) => b - a)
    return years.map((year, index) => {
      const all = grouped[year]
      const featured = index === 0 ? (all.find(a => a.hasImage) || null) : null
      return {
        year,
        count: all.length,
        featured,
        items: featured ? all.filter(a => a !== featured) : all,
      }
    })
  })

  function handleImageError (event) {
    event.target.style.display = 'none'
  }

  async function loadPressData () {
    try {
      const response = await fetch(assetBase + 'press.json')
      const data = await response.json()

      pressArticles.value = data.map(article => ({
        date: article.date,
        source: article.source,
        link: article.link,
        title: article.title || '',
        // Extract year from date format DD/MM/YYYY
        year: article.date.split('/')[2],
        hasImage: !!article.image,
        // Local lightweight thumbnail; fall back to a live screenshot when missing
        preview: article.image
          ? `${assetBase}${article.image}`
          : `https://api.microlink.io/?url=${encodeURIComponent(article.link)}&screenshot=true&meta=false&embed=screenshot.url`,
      }))
    } catch (error) {
      console.error('Error loading press data:', error)
    }
  }

  onMounted(() => {
    loadTVVideos()
    loadPressData()
  })
</script>

<style scoped>
/* ---------- TV stage ---------- */
.tv-stage {
    position: relative;
    background: #161a24;
    color: #fff;
    padding: 48px 32px 88px;
}

/* Same bouncing chevron as the home hero: hints there is more below */
.tv-scroll {
    position: absolute;
    left: 50%;
    bottom: 1.5rem;
    margin-left: -20px;
    color: #fff;
    opacity: 0.8;
    text-decoration: none;
    animation: tv-bounce 2.4s ease-in-out infinite;
}

.tv-scroll:hover {
    opacity: 1;
}

@keyframes tv-bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(10px); }
}

@media (prefers-reduced-motion: reduce) {
    .tv-scroll { animation: none; }
}

.tv-inner {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 28px;
}

.tv-head {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    gap: 24px;
    flex-wrap: wrap;
}

.tv-eyebrow {
    font-size: 13px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: #d98a99;
    font-weight: 600;
}

.tv-title {
    margin: 8px 0 0;
    font-family: 'Cormorant Garamond', serif;
    font-weight: 600;
    font-size: 64px;
    line-height: 1;
}

.tv-count {
    font-size: 15px;
    color: #c3c8d2;
}

.tv-main {
    display: flex;
    gap: 32px;
    flex-wrap: wrap;
    align-items: stretch;
}

.tv-player {
    flex: 2 1 640px;
    min-width: 0;
    border-radius: 14px;
    overflow: hidden;
    background: #000;
    box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45);
}

.tv-video {
    display: block;
    width: 100%;
    aspect-ratio: 16 / 9;
    background: #000;
    object-fit: contain;
}

.tv-info {
    flex: 1 1 280px;
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 18px;
    justify-content: center;
}

.tv-badge {
    align-self: flex-start;
    font-size: 12px;
    letter-spacing: 2px;
    text-transform: uppercase;
    border: 1px solid #d98a99;
    color: #f0b3be;
    border-radius: 999px;
    padding: 6px 12px;
    font-weight: 600;
}

.tv-name {
    margin: 0;
    font-family: 'Cormorant Garamond', serif;
    font-size: 48px;
    line-height: 1.05;
    font-weight: 600;
}

.tv-meta {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    font-size: 15px;
    color: #c3c8d2;
}

.tv-actions {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
    margin-top: 6px;
}

.fullscreen-button {
    color: #f0b3be !important;
    border-color: #d98a99 !important;
}

.tv-list-label {
    font-size: 13px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: #aab0bc;
    font-weight: 600;
    margin-bottom: -14px;
}

.tv-strip {
    display: flex;
    gap: 16px;
    overflow-x: auto;
    padding: 4px 4px 12px;
}

.tv-strip::-webkit-scrollbar {
    height: 6px;
}

.tv-strip::-webkit-scrollbar-thumb {
    background: #822433;
    border-radius: 3px;
}

.tv-card {
    flex: 0 0 232px;
    display: flex;
    flex-direction: column;
    text-align: left;
    color: inherit;
    font: inherit;
    cursor: pointer;
    padding: 0;
    border: 0;
    border-radius: 10px;
    overflow: hidden;
    background: #222735;
    transition: transform 0.2s ease, background 0.2s ease;
}

.tv-card:hover {
    background: #2b3142;
    transform: translateY(-2px);
}

.tv-card:focus-visible {
    outline: 2px solid #f0b3be;
    outline-offset: 2px;
}

.tv-card.active {
    outline: 2px solid #d98a99;
}

.tv-card-thumb {
    display: block;
    width: 100%;
    aspect-ratio: 16 / 9;
    object-fit: cover;
    background: #2b3142;
}

.tv-card-body {
    display: flex;
    flex-direction: column;
    padding: 10px 12px 12px;
    gap: 2px;
}

.tv-card-source {
    font-weight: 600;
    font-size: 15px;
}

.tv-card-date {
    font-size: 12.5px;
    color: #aab0bc;
}

/* ---------- News ---------- */
.news {
    padding: 88px 32px 96px;
}

.news-inner {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 80px;
}

.year-section {
    display: flex;
    flex-direction: column;
    gap: 36px;
}

.year-head {
    display: flex;
    align-items: baseline;
    gap: 24px;
    flex-wrap: wrap;
}

.year-title {
    margin: 0;
    font-family: 'Cormorant Garamond', serif;
    font-weight: 600;
    font-size: 120px;
    line-height: 0.9;
    color: #822433;
}

.year-count {
    font-size: 16px;
    color: #4a505d;
}

.news-source {
    font-size: 12px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: #822433;
    font-weight: 700;
}

.news-date {
    font-size: 14px;
    color: #4a505d;
    margin-top: 6px;
}

/* Media boxes: the source name shows through when the image is missing */
.news-media,
.feature-media {
    position: relative;
    overflow: hidden;
    background: linear-gradient(135deg, #822433 0%, #202f5e 100%);
}

.news-media {
    aspect-ratio: 16 / 10;
}

.news-fallback {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 16px;
    text-align: center;
    font-family: 'Cormorant Garamond', serif;
    font-size: 28px;
    font-weight: 600;
    color: rgba(255, 255, 255, 0.85);
}

.news-img {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
}

.feature {
    display: flex;
    flex-wrap: wrap;
    background: #fff;
    border-radius: 16px;
    overflow: hidden;
    box-shadow: 0 8px 28px rgba(32, 47, 94, 0.12);
    color: inherit;
    text-decoration: none;
    transition: box-shadow 0.3s ease, transform 0.3s ease;
}

.feature:hover {
    box-shadow: 0 14px 36px rgba(32, 47, 94, 0.2);
    transform: translateY(-2px);
}

.feature-media {
    flex: 1.3 1 480px;
    min-width: 0;
    min-height: 340px;
}

.feature-body {
    flex: 1 1 360px;
    padding: 40px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 16px;
}

.feature-title {
    margin: 0;
    font-family: 'Cormorant Garamond', serif;
    font-size: 40px;
    line-height: 1.1;
    font-weight: 600;
    color: #1d2230;
}

.news-cta {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 15px;
    color: #822433;
    font-weight: 600;
}

.news-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 28px;
}

.news-card {
    display: flex;
    flex-direction: column;
    background: #fff;
    border-radius: 14px;
    overflow: hidden;
    box-shadow: 0 4px 16px rgba(32, 47, 94, 0.09);
    color: inherit;
    text-decoration: none;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.news-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 10px 24px rgba(32, 47, 94, 0.18);
}

.news-card-body {
    position: relative;
    padding: 18px 20px 22px;
}

.news-icon {
    position: absolute;
    top: 18px;
    right: 18px;
    color: #822433;
    opacity: 0.6;
    transition: all 0.3s ease;
}

.news-card:hover .news-icon {
    opacity: 1;
    transform: translate(3px, -3px);
}

/* ---------- Responsive ---------- */
@media (max-width: 960px) {
    .tv-stage {
        padding: 48px 20px 88px;
    }

    .tv-title {
        font-size: 48px;
    }

    .tv-name {
        font-size: 38px;
    }

    .tv-player {
        flex-basis: 100%;
    }

    .news {
        padding: 56px 20px 64px;
    }

    .year-title {
        font-size: 84px;
    }

    .feature-body {
        padding: 28px;
    }

    .feature-title {
        font-size: 32px;
    }
}

@media (max-width: 600px) {
    .tv-card {
        flex-basis: 200px;
    }

    .year-title {
        font-size: 64px;
    }

    .tv-actions .v-btn {
        flex: 1 1 100%;
    }
}
</style>
