
import {
  initializeApp
} from "https://www.gstatic.com/firebasejs/10.14.1/firebase-app.js";

import {
  getFirestore,
  collection,
  addDoc,
  getDocs,
  serverTimestamp
} from "https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore.js";

import {
  firebaseConfig
} from "./firebase.js";

const $ = selector => document.querySelector(selector);

const screens = [
  "intro",
  "about",
  "cake",
  "quiz",
  "letter",
  "notes",
  "end"
];

let currentScreen = "intro";
let app = null;
let db = null;
let toastTimer;

function showToast(message) {
  const toast = $("#toast");
  toast.textContent = message;
  toast.hidden = false;

  clearTimeout(toastTimer);

  toastTimer = setTimeout(() => {
    toast.hidden = true;
  }, 3600);
}

function confetti() {
  const bits = ["💗", "🎀", "✨", "🌸", "🧁", "♡", "🦢"];

  for (let i = 0; i < 30; i++) {
    const el = document.createElement("span");

    el.className = "spark";
    el.textContent = bits[Math.floor(Math.random() * bits.length)];

    Object.assign(el.style, {
      position: "fixed",
      left: Math.random() * 100 + "vw",
      top: (55 + Math.random() * 35) + "vh",
      zIndex: 40,
      pointerEvents: "none",
      fontSize: "1.35rem",
      transition: "transform 1.7s ease, opacity 1.7s"
    });

    document.body.append(el);

    requestAnimationFrame(() => {
      el.style.transform =
        `translateY(-${120 + Math.random() * 130}px) rotate(${Math.random() * 100 - 50}deg)`;

      el.style.opacity = "0";
    });

    setTimeout(() => el.remove(), 1800);
  }
}

function goTo(name) {
  document.querySelectorAll(".screen").forEach(screen => {
    screen.classList.remove("active");
  });

  const target = $("#screen-" + name);

  if (!target) return;

  target.classList.add("active");
  currentScreen = name;

  $("#topbar").hidden = name === "intro";

  if (name !== "intro") {
    const idx = screens.indexOf(name);

    $("#pageIndicator").textContent =
      `${String(idx + 1).padStart(2, "0")} / 07`;
  }

  window.scrollTo({
    top: 0,
    behavior: "instant"
  });

  if (name === "notes") {
    loadPublicLetters();
  }
}

function nextScreen() {
  const idx = screens.indexOf(currentScreen);

  if (idx >= 0 && idx < screens.length - 1) {
    goTo(screens[idx + 1]);
  }
}

function prevScreen() {
  const idx = screens.indexOf(currentScreen);

  if (idx > 0) {
    goTo(screens[idx - 1]);
  }
}

document.querySelectorAll("[data-next]").forEach(button => {
  button.addEventListener("click", nextScreen);
});

document.querySelectorAll("[data-prev]").forEach(button => {
  button.addEventListener("click", prevScreen);
});

// INTRO

$("#openGift").addEventListener("click", () => {
  $("#gift").classList.add("gift-opening");
  confetti();

  setTimeout(() => {
    goTo("about");
  }, 650);
});

$("#restart").addEventListener("click", () => {
  goTo("intro");
});

// CAKE

$("#blow").addEventListener("click", () => {
  $("#flames").hidden = true;
  $("#wishResult").hidden = false;

  $("#blow").disabled = true;
  $("#blow").textContent = "WISH SENT ♡";

  confetti();
});

// QUIZ

const quiz = [
  ["Màu sắc yêu thích của Nhiii là gì?", ["Màu xanh dương", "Màu hằm", "Màu đỏ", "Màu trắng"], [1]],
  ["Món ăn yêu thích của Nhiii là gì?", ["Matcha", "Chocomint", "Dâu tây", "Chocolate"], [1]],
  ["Sở thích của Nhiii là gì?", ["Vẽ tranh", "Chụp ảnh", "Làm bánh", "Chơi game"], [2]],
  ['Ai là "vợ" Nhiii?', ["Jeong Woojin", "You", "Một con mều", "Bí mật quốc gia"], [0, 1]],
  ["Năm nay Nhiii bước sang tuổi bao nhiêu?", ["14", "15", "16", "17"], [2]],
  ["Website sinh nhật của Nhiii mang phong cách nào?", ["Cool ngầu màu đen", "Hồng pastel công chúa", "Vintage nâu be", "Tối giản trắng đen"], [1]],
  ["Nhiii thuộc team nào?", ["Chỉ thích mèo 🐱", "Chỉ thích chó 🐶", "Thích cả hai", "Không thích thú cưng"], [2]],
  ["Điều gì dễ khiến Nhiii vui nhất?", ["Được tặng quà", "Được khen đáng yêu", "Được ăn món mình thích", "Được mọi người quan tâm"], [3]],
  ["Biệt danh đặc biệt được chọn để xuất hiện trên website là gì?", ["🎀", "🎂", "🧸", "👑"], [1]],
  ["Muốn trở thành fan cứng của Nhiii thì mọi người cần làm gì?", ["Chúc mừng sinh nhật Nhiii", "Gửi lời nhắn đáng yêu", "Quan tâm đến Nhiii", "Tất cả những điều trên"], [3]],
  ["Nhiii thường có kiểu tính cách nào?", ["Hướng ngoại", "Hướng nội", "Lúc hướng nội lúc hướng ngoại", "Một con ngừi khó đoán"], [1]],
  ["Nếu có một ngày rảnh hoàn toàn, Nhiii sẽ chọn gì?", ["Làm bánh cả ngày", "Xem phim và ăn vặt", "Đi chơi với bạn", "Nằm chill ở nhà"], [2]],
  ["Nhiii thích kiểu quà sinh nhật nào?", ["Thư viết tay", "Thú bông", "Đồ handmade", "Bất ngờ gì cũng thích"], [3]],
  ["Một điều mọi người nghĩ Nhiii không thể thiếu mỗi ngày là gì?", ["Điện thoại", "Âm nhạc", "Đồ ăn ngon", "Giấc ngủ"], [2]],
  ["Nếu được đi du lịch, mọi người nghĩ Nhiii muốn đi đâu?", ["Hàn Quốc", "Nhật Bản", "Trung Quốc", "Đi đâu cũng được miễn vui"], [3]]
];

let qIndex = 0;
let score = 0;
let answered = false;

function renderQuestion() {
  answered = false;

  const q = quiz[qIndex];

  $("#qCount").textContent = `Câu ${qIndex + 1} / ${quiz.length}`;
  $("#quizBar").style.width = `${qIndex / quiz.length * 100}%`;

  $("#questionText").textContent = q[0];
  $("#answers").innerHTML = "";
  $("#feedback").textContent = "";
  $("#nextQuestion").hidden = true;

  q[1].forEach((answer, i) => {
    const button = document.createElement("button");

    button.type = "button";
    button.textContent = `${"ABCD"[i]}. ${answer}`;

    button.addEventListener("click", () => {
      if (answered) return;

      answered = true;

      const correct = q[2].includes(i);

      if (correct) score++;

      $("#feedback").textContent = correct
        ? "YAYYY, chính xác rồiii!! 💗"
        : "Hihi, tiếc xíu nhaaa 😼";

      [...$("#answers").children].forEach((el, j) => {
        if (q[2].includes(j)) {
          el.classList.add("correct");
        } else if (j === i) {
          el.classList.add("wrong");
        }

        el.disabled = true;
      });

      $("#nextQuestion").hidden = false;
    });

    $("#answers").append(button);
  });
}

function finishQuiz() {
  $("#questionText").textContent = "";
  $("#answers").innerHTML = "";
  $("#nextQuestion").hidden = true;
  $("#quizBar").style.width = "100%";
  $("#qCount").textContent = "FINISHED ♡";

  let message;

  if (score <= 3) {
    message = "Hmmm, có vẻ mọi người cần tìm hiểu Nhiii thêm ồiii =)))";
  } else if (score <= 6) {
    message = "Cũng biết kha khá về tuii đấy nháaa 😼";
  } else if (score <= 9) {
    message = "Ủa alo, sao hiểu tui dữ vậyyy 🙀";
  } else if (score <= 14) {
    message = "CHÍNH THỨC LÀ FAN CỨNG CỦA NHIII! Xin tặng bạn một chiếc vương miện công chúaaa 👑";
  } else {
    message = "Bộ thíc tui hay gì mò hỉu tui hơn cả tui nữa daa😽";
  }

  $("#scoreResult").hidden = false;

  $("#scoreResult").innerHTML = `
    <h2>Bạn được ${score}/15 điểm 💗</h2>
    <p>${message}</p>
    <button class="soft" id="playAgain" type="button">
      CHƠI LẠI ♡
    </button>
  `;

  $("#playAgain").addEventListener("click", () => {
    qIndex = 0;
    score = 0;

    $("#scoreResult").hidden = true;
    renderQuestion();
  });
}

$("#nextQuestion").addEventListener("click", () => {
  qIndex++;

  if (qIndex < quiz.length) {
    renderQuestion();
  } else {
    finishQuiz();
  }
});

renderQuestion();

// FIREBASE

function initFirebase() {
  if (!firebaseConfig?.apiKey || !firebaseConfig?.projectId) {
    return false;
  }

  if (!app) {
    app = initializeApp(firebaseConfig);
    db = getFirestore(app);
  }

  return true;
}

// LETTER CARD

function makeLetterCard(data) {
  const card = document.createElement("article");
  card.className = "letter-card";

  const tease = document.createElement("div");
  tease.className = "letter-tease";

  const sticker = document.createElement("div");
  sticker.className = "letter-sticker";
  sticker.textContent = data.sticker || "💌";

  const name = document.createElement("b");
  name.textContent = data.nickname || "Một người bạn";

  const status = document.createElement("p");
  status.className = "letter-status";
  status.textContent = "💗 A LITTLE LOVE LETTER";

  const hint = document.createElement("p");
  hint.className = "tiny";
  hint.textContent = "Bấm để mở thiệp 💌";

  tease.append(sticker, name, status, hint);

  const body = document.createElement("div");
  body.className = "letter-message";

  const title = document.createElement("b");
  title.textContent = `${data.nickname || "Một người bạn"} ${data.sticker || "💌"}`;

  const message = document.createElement("p");
  message.textContent = data.message || "";

  const sign = document.createElement("span");
  sign.className = "tiny";
  sign.textContent = "A little love note for Nhiii ♡";

  body.append(title, message, sign);
  card.append(tease, body);

  card.addEventListener("click", () => {
    card.classList.toggle("open");
  });

  return card;
}

// LOAD ALL LETTERS

async function loadPublicLetters() {
  const host = $("#publicLetters");
  const status = $("#publicStatus");

  if (!initFirebase()) {
    host.innerHTML = `
      <p class="tiny">
        Chưa kết nối được Firebase. Vui lòng thử lại sau nha 💗
      </p>
    `;
    return;
  }

  host.innerHTML = `
    <p class="tiny">Đang tải những chiếc thư đáng yêu...</p>
  `;

  try {
    // Không dùng where/orderBy nên không cần composite index.
    const snap = await getDocs(collection(db, "letters"));

    const letters = [];

    snap.forEach(item => {
      letters.push({
        id: item.id,
        ...item.data()
      });
    });

    // Sắp xếp trên trình duyệt để tránh cần index.
    letters.sort((a, b) => {
      const timeA = a.createdAt?.toMillis?.() || 0;
      const timeB = b.createdAt?.toMillis?.() || 0;
      return timeB - timeA;
    });

    host.innerHTML = "";

    if (letters.length === 0) {
      host.innerHTML = `
        <p class="tiny">
          Chưa có lời chúc nào. Hãy là người đầu tiên gửi thư nèee 💗
        </p>
      `;

      status.textContent = "Đang chờ những chiếc thư đầu tiên 💌";
      return;
    }

    letters.forEach(letter => {
      host.append(makeLetterCard(letter));
    });

    status.textContent =
      `Có ${letters.length} chiếc thư được gửi đến Nhiii 💗`;

  } catch (err) {
    console.error("LOAD LETTERS ERROR:", err);

    host.innerHTML = `
      <p class="tiny">
        Chưa tải được thư. Vui lòng thử tải lại trang nha 💗
      </p>
    `;

    status.textContent =
      "Lỗi tải thư: " + (err.code || err.message || "Không rõ lỗi");
  }
}

// SEND LETTER

$("#letterForm").addEventListener("submit", async e => {
  e.preventDefault();

  if (!initFirebase()) {
    showToast("Website chưa kết nối Firebase nha 💗");
    return;
  }

  const nickname = $("#nickname").value.trim();
  const message = $("#message").value.trim();
  const sticker = $("#sticker").value;

  if (!nickname || !message) {
    showToast("Điền tên và lời nhắn trước nhaaa 💌");
    return;
  }

  if (nickname.length > 40 || message.length > 1500) {
    showToast("Nội dung thư vượt quá giới hạn rồi nha 💗");
    return;
  }

  const submitButton = $("#letterForm button[type='submit']");
  submitButton.disabled = true;
  submitButton.textContent = "SENDING... ♡";

  try {
    await addDoc(collection(db, "letters"), {
      nickname,
      message,
      sticker,
      createdAt: serverTimestamp()
    });

    $("#letterForm").reset();
    $("#sentMessage").hidden = false;

    showToast("YAYYY!! Chiếc thư đã được gửi đến Nhiii 💌");

    await loadPublicLetters();

  } catch (err) {
    console.error("SEND LETTER ERROR:", err);

    showToast(
      "Chưa gửi được thư: " + (err.code || "Vui lòng thử lại")
    );

  } finally {
    submitButton.disabled = false;
    submitButton.textContent = "SEND MY LETTER ♡";
  }
});

// MUSIC BOX

let audioCtx = null;
let musicTimer = null;
let musicOn = false;
let noteIndex = 0;

const notes = [
  261.63, 329.63, 392, 523.25,
  392, 329.63, 293.66, 349.23,
  440, 587.33, 440, 349.23
];

function playNote(freq) {
  if (!audioCtx) return;

  const now = audioCtx.currentTime;

  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();

  osc.type = "sine";
  osc.frequency.value = freq;

  gain.gain.setValueAtTime(.0001, now);
  gain.gain.exponentialRampToValueAtTime(.045, now + .03);
  gain.gain.exponentialRampToValueAtTime(.0001, now + .9);

  osc.connect(gain);
  gain.connect(audioCtx.destination);

  osc.start(now);
  osc.stop(now + .95);
}

$("#musicToggle").addEventListener("click", async () => {
  if (!musicOn) {
    audioCtx = audioCtx ||
      new (window.AudioContext || window.webkitAudioContext)();

    await audioCtx.resume();

    musicOn = true;

    $("#musicToggle").textContent = "♫ PAUSE MUSIC";
    $("#musicToggle").setAttribute("aria-pressed", "true");

    playNote(notes[noteIndex++ % notes.length]);

    musicTimer = setInterval(() => {
      playNote(notes[noteIndex++ % notes.length]);
    }, 480);

  } else {
    musicOn = false;

    clearInterval(musicTimer);

    $("#musicToggle").textContent = "♫ PLAY MUSIC";
    $("#musicToggle").setAttribute("aria-pressed", "false");
  }
});

// INITIALIZE

if (initFirebase()) {
  loadPublicLetters();
}
