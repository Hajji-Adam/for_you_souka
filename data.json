const photoElement = document.getElementById('photo');
const poemElement = document.getElementById('poem');
const prevBtn = document.getElementById('prevBtn');
const nextBtn = document.getElementById('nextBtn');
const musicToggle = document.getElementById('musicToggle');
const bgMusic = document.getElementById('bgMusic');

// 8 Slides, update the poems as you like!
const slides = [
  {
    photo: "images/1.jpg",
    poem: "At sunrise, golden threads unfold,\nA whisper of warmth, a promise retold."
  },
  {
    photo: "images/2.jpg",
    poem: "Beneath a blossom’s silent hue,\nOld memories awake, and dreams renew."
  },
  {
    photo: "images/3.jpg",
    poem: "Through city lights that softly blend,\nI trace the maps you used to send."
  },
  {
    photo: "images/4.jpg",
    poem: "The forest listens, dusk descends,\nEach leaf a tale the evening sends."
  },
  {
    photo: "images/5.jpg",
    poem: "Ocean’s hush and salted spray,\nTide-worn secrets carried away."
  },
  {
    photo: "images/6.jpg",
    poem: "Late stars blink on velvet skies,\nTheir ancient call in your eyes."
  },
  {
    photo: "images/7.jpg",
    poem: "Lanterns drift on gentle streams,\nGuided softly by our dreams."
  },
  {
    photo: "images/8.jpg",
    poem: "The final page, just for you —\nWhispers linger, always true."
  }
];

let currentIndex = 0;
let musicPlaying = false;

function showSlide(index) {
  if (index < 0) index = slides.length - 1;
  if (index >= slides.length) index = 0;
  currentIndex = index;

  // Simple fade animation
  const book = document.getElementById('book');
  book.style.opacity = '0.3';
  
  setTimeout(() => {
    photoElement.src = slides[index].photo;
    poemElement.textContent = slides[index].poem;
    book.style.opacity = '1';
  }, 200);
}

// Navigation
prevBtn.addEventListener('click', () => {
  showSlide(currentIndex - 1);
});

nextBtn.addEventListener('click', () => {
  showSlide(currentIndex + 1);
});

// Music
musicToggle.addEventListener('click', () => {
  if (musicPlaying) {
    bgMusic.pause();
    musicToggle.textContent = '🔇';
    musicPlaying = false;
  } else {
    bgMusic.play().then(() => {
      musicToggle.textContent = '🔊';
      musicPlaying = true;
    }).catch(() => {
      musicToggle.textContent = '🔇';
      console.log('Could not play audio');
    });
  }
});

// Initialize on page load
window.addEventListener('load', () => {
  showSlide(0);
  // Try to start music
  bgMusic.play().then(() => {
    musicPlaying = true;
    musicToggle.textContent = '🔊';
  }).catch(() => {
    musicPlaying = false;
    musicToggle.textContent = '🔇';
    // Most browsers need user interaction first
  });
});
