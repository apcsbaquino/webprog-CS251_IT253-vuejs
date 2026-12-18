<template>
  <div class="site">
    <header class="banner">
      <div>
        <h1>Clem's Little Corner ♡</h1>
        <p>a tiny collection of things that make me, me ✧</p>
      </div>
    </header>

    <nav>
      <div class="brand">૮₍ ˶ᵔ ᵕ ᵔ˶ ₎ა Clem's Space</div>
      <div class="nav-links">
        <a href="#about">About</a>
        <a href="#it-exp">IT Life</a>
        <a href="#interests">Interests</a>
        <a href="#food-faves">Food</a>
        <a href="#goals">Dreams</a>
        <a href="#gallery">Gallery</a>
        <a href="#guestbook">Guestbook</a>
      </div>
      <button class="theme-btn" @click="toggleTheme">
        {{ darkMode ? '☀️ Light' : '🌙 Night' }}
      </button>
    </nav>

    <main class="layout">
      <aside class="column left-column">
        <section class="panel profile">
          <img class="avatar" src="profile.jpeg" alt="Profile picture">
          <h2>Samantha Erin B. Aquino</h2>
          <div class="status">● ONLINE & CODING</div>
          <div class="tags">
            <span class="tag">★ STEM GIRL</span>
            <span class="tag">🦋 COLLECTOR</span>
            <span class="tag">🎮 GAMER</span>
          </div>
          <ul>
            <li>♡ Nickname: Clem</li>
            <li>♡ Course: BSIT</li>
            <li>♡ College: APC</li>
            <li>♡ Location: Philippines 🇵🇭</li>
            <li>♡ Birthday: September 13</li>
          </ul>
          <p class="profile-deco">🪻 ✿ 🦋 ✿ 🪻</p>
        </section>

        <section class="panel">
          <h3>✧ quick links ✧</h3>
          <div class="side-links">
            <a href="#about">♡ About me</a>
            <a href="#it-exp">⌨️ IT experience</a>
            <a href="#interests">🎮 Interests</a>
            <a href="#food-faves">🍝 Comfort foods</a>
            <a href="#goals">🌠 Dreams</a>
            <a href="#gallery">📷 Gallery</a>
          </div>
        </section>

        <section class="panel">
          <h3>currently into...</h3>
          <p class="small-text">
            🦋 Butterfly collecting<br>
            💻 Web development<br>
            🎮 Gaming<br>
            📚 Learning random things
          </p>
        </section>
      </aside>

      <div class="column">
        <section class="panel welcome">
          <h2>HELLO! ୨୧</h2>
          <p>
            Welcome to my personal website! I made this little
            space to show the things I love and to express myself.
            Feel free to look around! This site is still under
            construction, and I'm still figuring things out
            since I'm new to all of this. ♡
          </p>
          <div class="welcome-art">🌷 ૮₍ ˶ᵔ ᵕ ᵔ˶ ₎ა 🌷</div>
          <div class="visitor">
            you are visitor number
            <strong>{{ visitorCount }}</strong>
            ✧ thanks for stopping by!
          </div>
        </section>

        <section class="panel" id="about">
          <h2>୨୧ About Me ♡</h2>
          <p>
            Hi! I'm <strong>Samantha Erin B. Aquino</strong>,
            but you can call me <strong>Clem</strong>.
            I'm an Information Technology student at
            <strong>Asia Pacific College (APC)</strong>
            in the Philippines.
          </p>
          <br>
          <p>
            I'm interested in technology, science, and creative
            projects. I enjoy learning how things work behind
            the screen and exploring ways to combine creativity
            with problem-solving. 💻
          </p>
          <div class="cards">
            <div class="card">
              <h3>♡ A few things about me</h3>
              <ul>
                <li>Curious about how things work.</li>
                <li>Enjoy creative projects.</li>
                <li>Love science and technology.</li>
              </ul>
            </div>
            <div class="card">
              <h3>✧ Quick facts</h3>
              <p>Favorite butterfly: Papilio maackii 🦋</p>
              <p>Course: BSIT</p>
              <p>College: APC</p>
            </div>
          </div>
        </section>

        <section class="panel" id="it-exp">
          <h2>⌨️ IT Experience & Technical Journey</h2>
          <p>
            I'm still learning, but I enjoy getting hands-on
            with code, design, and systems. Here are a few
            things I've worked on:
          </p>
          <div class="cards">
            <article class="card">
              <h3>✦ College activities</h3>
              <p>Joined activities organized by student communities, including JPCS-APC and AWS groups.</p>
            </article>
            <article class="card">
              <h3>▦ Databases</h3>
              <p>Worked with databases, organizing information and managing records.</p>
            </article>
            <article class="card">
              <h3>🎮 Game programming</h3>
              <p>Collaborated with classmates to design and code an interactive game using Data Structures and Algorithms concepts.</p>
            </article>
            <article class="card">
              <h3>🎨 UI/UX Design</h3>
              <p>Enjoy prototyping interfaces and making websites and applications easier to use.</p>
            </article>
          </div>
        </section>

        <section class="panel" id="interests">
          <h2>૮₍´｡ᵔ ꈊ ᵔ｡₎ა Hobbies & Curiosities</h2>
          <div class="cards">
            <article class="card">
              <h3>🎮 Games</h3>
              <p>Soulslike games, especially Elden Ring and Dark Souls. I like a good challenge!</p>
            </article>
            <article class="card">
              <h3>📚 Learning things</h3>
              <p>World history, geography, maps, and all kinds of random topics.</p>
            </article>
            <article class="card">
              <h3>🐾 Cats</h3>
              <p>Spending time with cats and making sure they're happy and spoiled.</p>
            </article>
            <article class="card">
              <h3>🧩 Puzzles</h3>
              <p>Rubik's cubes, logic puzzles, and anything that makes me think.</p>
            </article>
            <article class="card full">
              <h3>🦋 My Butterfly Collection</h3>
              <p>
                One of my favorite hobbies is collecting
                framed butterfly specimens, especially
                swallowtails. My all-time favorite is
                the iridescent Papilio maackii.
                I love their colors and patterns. 🌿
              </p>
            </article>
          </div>
        </section>

        <section class="panel" id="food-faves">
          <h2>🍝 Comfort Foods ♡</h2>
          <div class="food-grid">
            <food-item />
            <food-item2 />
          </div>
        </section>

        <section class="panel" id="goals">
          <h2>( *ฅ́˘ฅ̀*) Goals & Big Dreams ✧</h2>
          <div class="cards">
            <article class="card">
              <h3>🎓 Academic goal</h3>
              <p>Graduate from Asia Pacific College as a Summa Cum Laude.</p>
            </article>
            <article class="card">
              <h3>🌷 A good life</h3>
              <p>Build an honest, comfortable, peaceful, and fulfilling life.</p>
            </article>
            <article class="card full">
              <h3>✈️ Places to see</h3>
              <p>Travel around the world and explore new countries with my family someday. 🗺️</p>
            </article>
          </div>
          <div class="quote">
            🎀 Breaking Stereotypes in Tech 🎀<br>
            I want to show that women can do well in STEM,
            lead projects, and build amazing things.
          </div>
        </section>

        <section class="panel" id="gallery">
          <h2>( ˶ˆ꒳ˆ˵ ) Clem's Picture Gallery 📷</h2>
          <p class="gallery-intro">
            A few snapshots of things and people I love.
            Click a photo to take a closer look! ♡
          </p>
          <div class="filters">
            <button
              v-for="filter in filters"
              :key="filter"
              :class="{ active: activeFilter === filter }"
              @click="activeFilter = filter">
              {{ filter }}
            </button>
          </div>
          <div class="gallery">
            <button
              class="gallery-item"
              v-for="photo in filteredPhotos"
              :key="photo.title"
              @click="selectedPhoto = photo">
              <img :src="photo.src" :alt="photo.title" loading="lazy">
              <span>{{ photo.emoji }} {{ photo.title }}</span>
            </button>
          </div>
        </section>
      </div>

      <aside class="column right-column">
        <section class="panel">
          <h3>♡ site menu</h3>
          <div class="side-links">
            <a href="#guestbook">💌 Guestbook</a>
            <a href="#interests">🦋 Favorite things</a>
            <a href="#food-faves">🥞 Comfort foods</a>
            <a href="#it-exp">⌨️ My IT corner</a>
            <a href="#gallery">📸 Gallery</a>
            <a href="#goals">🌱 Future plans</a>
          </div>
          <div class="mascot">🐈</div>
          <p class="center small-text">a tiny visitor says hi!</p>
        </section>

        <section class="panel" id="guestbook">
          <h2>💌 Guestbook</h2>
          <p class="small-text">
            Leave a little message before you go!
            Your entry stays in this browser. ♡
          </p>
          <form class="guest-form" @submit.prevent="addGuest">
            <input v-model.trim="guestName" placeholder="your name / nickname" maxlength="30" required>
            <textarea v-model.trim="guestMessage" placeholder="write something nice..." maxlength="240" required></textarea>
            <button type="submit">sign my guestbook ♡</button>
          </form>
          <div class="guest-list">
            <div class="guest-entry" v-for="entry in guestbook" :key="entry.id">
              <strong>{{ entry.name }}</strong> · {{ entry.date }}<br>
              {{ entry.message }}
            </div>
            <p v-if="guestbook.length === 0" class="small-text">
              No messages yet. Be the first! ✧
            </p>
          </div>
        </section>

        <section class="panel">
          <h3>✿ little reminder</h3>
          <p class="small-text">
            Take your time, stay curious, and don't forget
            to enjoy the little things. ♡
          </p>
          <div class="mascot">🌼 🐛 🌱</div>
        </section>
      </aside>
    </main>

    <footer>
      <div class="footer-deco">୨୧ ┈┈┈ ૮₍ ˶•⤙• ˶₎ა ┈┈┈ ୨୧</div>
      <p>Thanks for visiting my little corner of the internet! ♡</p>
      <p>Made with love, curiosity, and probably too many tabs open.</p>
      <p>WEBPROG · Personal Website Project · © {{ year }} Clem</p>
      <a href="https://apc.edu.ph" target="_blank" rel="noopener noreferrer">
        Asia Pacific College ↗
      </a>
    </footer>

    <transition name="fade">
      <div class="modal" v-if="selectedPhoto" @click.self="selectedPhoto = null">
        <div class="modal-content">
          <h3>{{ selectedPhoto.emoji }} {{ selectedPhoto.title }}</h3>
          <img :src="selectedPhoto.src" :alt="selectedPhoto.title">
          <button @click="selectedPhoto = null">close ♡</button>
        </div>
      </div>
    </transition>

    <span
      v-for="sparkle in sparkles"
      :key="sparkle.id"
      class="sparkle"
      :style="sparkle.style">
      {{ sparkle.symbol }}
    </span>
  </div>
</template>

<script>
export default {
  data() {
    return {
      darkMode: localStorage.getItem('clem-theme') === 'dark',
      visitorCount: 0,
      activeFilter: 'All',
      selectedPhoto: null,
      guestName: '',
      guestMessage: '',
      guestbook: [],
      year: new Date().getFullYear(),
      filters: ['All', 'Butterflies', 'People', 'Cosplay', 'Cats'],
      sparkles: [],
      photos: [
        {
          title: 'Butterflies',
          emoji: '🦋',
          category: 'Butterflies',
          src: 'https://as-prod.asyncgw.teams.microsoft.com/v1/objects/0-jhb-d2-ba933b112f1f3ec14c53570f513c2f6f/views/imgpsh_fullsize'
        },
        {
          title: 'My BFF Liz',
          emoji: '🌸',
          category: 'People',
          src: 'https://as-prod.asyncgw.teams.microsoft.com/v1/objects/0-jhb-d3-f1890f71d88572407fe5c579468cb894/views/imgpsh_fullsize'
        },
        {
          title: 'Reze Arc',
          emoji: '💻',
          category: 'Cosplay',
          src: 'https://as-prod.asyncgw.teams.microsoft.com/v1/objects/0-jhb-d9-ccc10a20a0c9bf11e874a56263ee9d5c/views/imgpsh_fullsize'
        },
        {
          title: 'My kitten Vani',
          emoji: '🐱',
          category: 'Cats',
          src: 'vani.jpeg'
        },
        {
          title: 'Fem Draco cosplay',
          emoji: '🎮',
          category: 'Cosplay',
          src: 'draco.jpeg'
        },
        {
          title: 'My cat Patches',
          emoji: '🐾',
          category: 'Cats',
          src: 'image (6).jpeg'
        }
      ]
    }
  },
  computed: {
    filteredPhotos() {
      if (this.activeFilter === 'All') return this.photos
      return this.photos.filter(photo => photo.category === this.activeFilter)
    }
  },
  methods: {
    toggleTheme() {
      this.darkMode = !this.darkMode
      document.body.classList.toggle('dark', this.darkMode)
      localStorage.setItem('clem-theme', this.darkMode ? 'dark' : 'light')
    },
    addGuest() {
      const entry = {
        id: Date.now(),
        name: this.guestName,
        message: this.guestMessage,
        date: new Date().toLocaleDateString()
      }
      this.guestbook.unshift(entry)
      localStorage.setItem('clem-guestbook', JSON.stringify(this.guestbook))
      this.guestName = ''
      this.guestMessage = ''
    },
    makeSparkles() {
      const symbols = ['✧', '♡', '✿', '⋆']
      this.sparkles = Array.from({ length: 12 }, (_, index) => ({
        id: index,
        symbol: symbols[index % symbols.length],
        style: {
          left: Math.random() * 100 + '%',
          bottom: '-30px',
          fontSize: 12 + Math.random() * 13 + 'px',
          animationDelay: Math.random() * 7 + 's',
          animationDuration: 5 + Math.random() * 5 + 's'
        }
      }))
    }
  },
  mounted() {
    document.body.classList.toggle('dark', this.darkMode)
    this.visitorCount = Number(localStorage.getItem('clem-visits') || 0) + 1
    localStorage.setItem('clem-visits', this.visitorCount)
    try {
      this.guestbook = JSON.parse(localStorage.getItem('clem-guestbook') || '[]')
    } catch {
      this.guestbook = []
    }
    this.makeSparkles()
  }
}
</script>

<style>
:root {
  --pink: #f4c8d9;
  --pink-dark: #d98eae;
  --pink-light: #fff0f5;
  --green: #dce8b9;
  --green-dark: #9eae72;
  --cream: #fffdf0;
  --ink: #665b52;
  --muted: #988a80;
  --line: #c7c99d;
  --panel: rgba(255, 253, 240, 0.96);
}

*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
  scroll-padding-top: 80px;
}

body {
  font-family: 'Quicksand', sans-serif;
  color: var(--ink);
  background: #f8e5ed;
  background-image:
    radial-gradient(#ffffff 1px, transparent 1px),
    linear-gradient(135deg, #f8e5ed, #edf0d8);
  background-size: 16px 16px, 100% 100%;
  transition: 0.3s;
}

body.dark {
  --pink: #674d65;
  --pink-dark: #d69ab9;
  --pink-light: #49394b;
  --green: #526344;
  --green-dark: #a5b781;
  --cream: #282c27;
  --ink: #f4e9e7;
  --muted: #c3b4b0;
  --line: #74805c;
  --panel: #2b2f27;
  background: #282c31;
}

button, input, textarea { font: inherit; }
button { cursor: pointer; }
a { color: inherit; }

.site {
  width: min(1160px, 96%);
  margin: 24px auto;
  padding: 10px;
  background: var(--panel);
  border: 2px solid var(--line);
  outline: 5px solid #ffffff55;
  box-shadow: 0 8px 28px #765b5b20;
}

.banner {
  min-height: 145px;
  display: flex;
  align-items: end;
  padding: 20px;
  border: 1px solid var(--line);
  border-radius: 5px;
  background:
    linear-gradient(#f4c8d955, #dce8b955),
    url("https://images.unsplash.com/photo-1490750967868-88aa4486c946?auto=format&fit=crop&w=1600&q=85")
    center 45% / cover;
  position: relative;
  overflow: hidden;
}

.banner::after {
  content: "✿ ୨୧ ✿ ୨୧ ✿ ୨୧ ✿";
  position: absolute;
  right: 15px;
  top: 12px;
  color: white;
  font-size: 20px;
  letter-spacing: 5px;
  animation: float 4s ease-in-out infinite alternate;
}

.banner h1 {
  font-family: 'Yomogi', cursive;
  color: white;
  font-size: clamp(30px, 5vw, 48px);
  text-shadow: 2px 3px 0 #a87991;
}

.banner p {
  color: white;
  font-size: 12px;
  text-shadow: 1px 2px 3px #665b52;
}

nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
  padding: 10px;
  margin: 10px 0;
  background: var(--green);
  border: 1px solid var(--line);
  border-radius: 5px;
  position: sticky;
  top: 5px;
  z-index: 10;
}

.brand { font-weight: 700; white-space: nowrap; }
.nav-links { display: flex; flex-wrap: wrap; justify-content: center; gap: 5px; }

.nav-links a, .theme-btn {
  text-decoration: none;
  background: var(--cream);
  border: 1px solid var(--line);
  padding: 7px 10px;
  border-radius: 4px;
  font-size: 11px;
  font-weight: 700;
  transition: 0.2s;
}

.nav-links a:hover, .theme-btn:hover {
  background: var(--pink);
  transform: translateY(-2px);
}

.theme-btn { color: var(--ink); background: var(--pink-light); }

.layout {
  display: grid;
  grid-template-columns: 0.85fr 2fr 0.9fr;
  gap: 12px;
  align-items: start;
}

.column { display: flex; flex-direction: column; gap: 12px; min-width: 0; }

.panel {
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 5px;
  padding: 13px;
  box-shadow: 3px 4px 0 #b9999920;
}

.panel h2, .panel h3 { color: var(--pink-dark); font-family: 'Yomogi', cursive; margin-bottom: 10px; }
.panel h2 { font-size: 24px; }
.panel h3 { font-size: 19px; }

.profile { text-align: center; }
.avatar {
  width: 100%;
  aspect-ratio: 1;
  object-fit: cover;
  border: 5px solid #f4d4df;
  outline: 1px solid var(--pink-dark);
}
.profile h2 { margin: 10px 0 3px; color: var(--ink); }
.status { color: var(--green-dark); font-size: 11px; font-weight: 700; }
.tags { display: flex; flex-wrap: wrap; justify-content: center; gap: 5px; margin: 10px 0; }
.tag {
  padding: 5px 8px;
  background: var(--pink-light);
  border: 1px dashed var(--pink-dark);
  border-radius: 20px;
  font-size: 10px;
}
.profile ul { list-style: none; text-align: left; font-size: 11px; line-height: 2; }
.profile-deco { font-size: 22px; margin-top: 8px; }

.welcome { text-align: center; padding: 22px; }
.welcome h2 { font-size: 34px; }
.welcome p { font-size: 13px; line-height: 1.8; }
.welcome-art { font-size: 38px; margin: 12px; animation: bob 3s infinite ease-in-out; }
.visitor { border-top: 1px dashed var(--line); padding-top: 10px; font-size: 11px; color: var(--pink-dark); }

.side-links { display: flex; flex-direction: column; gap: 6px; }
.side-links a {
  text-decoration: none;
  padding: 9px;
  border: 1px solid var(--line);
  border-radius: 4px;
  background: linear-gradient(90deg, var(--green), var(--cream));
  font-size: 12px;
  font-weight: 700;
  transition: 0.2s;
}
.side-links a:hover { padding-left: 16px; background: var(--pink-light); }

.small-text { font-size: 12px; line-height: 1.8; }
.cards { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin-top: 12px; }
.card { background: var(--cream); border: 1px solid var(--line); border-radius: 5px; padding: 12px; }
.card h3 { font-size: 17px; }
.card p, .card li { font-size: 12px; line-height: 1.8; }
.card ul { padding-left: 17px; }
.full { grid-column: 1 / -1; }

.food-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  justify-content: center;
}

.quote {
  margin-top: 12px;
  padding: 14px;
  background: var(--pink-light);
  border: 1px dashed var(--pink-dark);
  border-radius: 5px;
  text-align: center;
  font-family: 'Yomogi', cursive;
  font-size: 16px;
  line-height: 1.7;
}

.gallery-intro { font-size: 12px; line-height: 1.7; margin-bottom: 12px; }
.filters { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 12px; }
.filters button {
  background: var(--green);
  border: 1px solid var(--line);
  border-radius: 20px;
  padding: 6px 10px;
  color: var(--ink);
  font-size: 11px;
}
.filters button.active { background: var(--pink); border-color: var(--pink-dark); }
.gallery { display: grid; grid-template-columns: repeat(3, 1fr); gap: 9px; }
.gallery-item { border: 1px solid var(--line); background: var(--cream); padding: 6px; border-radius: 4px; transition: 0.2s; }
.gallery-item:hover { transform: translateY(-4px) rotate(-1deg); box-shadow: 0 5px 12px #9d829333; }
.gallery-item img { width: 100%; aspect-ratio: 1; object-fit: cover; display: block; }
.gallery-item span { display: block; padding: 6px 2px; font-size: 11px; font-weight: 700; }

.guest-form { display: flex; flex-direction: column; gap: 7px; margin-top: 10px; }
.guest-form input, .guest-form textarea {
  width: 100%;
  padding: 9px;
  background: var(--cream);
  color: var(--ink);
  border: 1px solid var(--line);
  border-radius: 4px;
  font-size: 12px;
}
.guest-form textarea { min-height: 75px; resize: vertical; }
.guest-form button {
  padding: 9px;
  background: var(--pink);
  color: var(--ink);
  border: 1px solid var(--pink-dark);
  border-radius: 4px;
  font-weight: 700;
  font-size: 12px;
}
.guest-list { max-height: 200px; overflow-y: auto; margin-top: 10px; }
.guest-entry { padding: 9px 0; border-bottom: 1px dashed var(--line); font-size: 11px; line-height: 1.6; }
.guest-entry strong { color: var(--pink-dark); }

.mascot { text-align: center; font-size: 38px; margin-top: 15px; animation: bob 3s infinite; }
.center { text-align: center; }

footer {
  margin-top: 12px;
  padding: 18px;
  text-align: center;
  background: var(--green);
  border: 1px solid var(--line);
  border-radius: 4px;
  font-size: 11px;
  line-height: 2;
}
footer a { color: var(--pink-dark); }
.footer-deco { font-size: 20px; color: var(--pink-dark); }

.modal {
  position: fixed;
  inset: 0;
  z-index: 30;
  background: #302634bb;
  display: grid;
  place-items: center;
  padding: 20px;
}
.modal-content {
  background: var(--panel);
  border: 2px solid var(--pink-dark);
  border-radius: 7px;
  padding: 15px;
  text-align: center;
  max-width: 520px;
  width: 100%;
}
.modal-content img { max-width: 100%; max-height: 65vh; object-fit: contain; margin-bottom: 10px; }
.modal-content button { padding: 8px 18px; background: var(--green); border: 1px solid var(--line); border-radius: 4px; color: var(--ink); }

.fade-enter-active, .fade-leave-active { transition: 0.2s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

.sparkle { position: fixed; pointer-events: none; color: #d98eae; animation: rise 7s linear infinite; z-index: 20; }

@keyframes bob { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-8px); } }
@keyframes float { from { transform: translateX(0); } to { transform: translateX(-15px); } }
@keyframes rise { 0% { transform: translateY(10vh); opacity: 0; } 20% { opacity: 0.8; } 100% { transform: translateY(-110vh) rotate(150deg); opacity: 0; } }

@media (max-width: 850px) {
  .layout { grid-template-columns: 1fr 2fr; }
  .right-column { grid-column: 1 / -1; display: grid; grid-template-columns: 1fr 1fr; }
}

@media (max-width: 600px) {
  .layout { grid-template-columns: 1fr; }
  nav { position: static; flex-direction: column; }
  .left-column, .right-column { display: grid; grid-template-columns: 1fr 1fr; }
  .gallery { grid-template-columns: repeat(2, 1fr); }
  .cards { grid-template-columns: 1fr; }
  .full { grid-column: auto; }
}

@media (max-width: 390px) {
  .left-column, .right-column { display: flex; }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation: none !important; transition: none !important; scroll-behavior: auto !important; }
}
</style>
