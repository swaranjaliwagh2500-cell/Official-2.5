index.html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#f5f4f0">
<title>My Portfolio</title>
<style>
:root{--bg:#f5f4f0;--ink:#27332e;--muted:#68756e;--green:#648471;--clay:#bb8c70;--line:#dce1dc;--shadow:0 12px 35px #28382f12}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:76px}
body{margin:0;color:var(--ink);background:radial-gradient(ellipse at 85% 5%,#e5eee8,transparent 35%),radial-gradient(ellipse at 5% 45%,#f0e8df,transparent 32%),var(--bg);font:16px/1.6 system-ui,-apple-system,"Segoe UI",sans-serif}
a{color:inherit;text-decoration:none}
button,input{font:inherit}
.wrap{width:min(1040px,calc(100% - 36px));margin:auto}
.nav{position:sticky;top:0;z-index:3;background:#f5f4f0ed;backdrop-filter:blur(12px);border-bottom:1px solid #27332e12}
.navin{height:62px;display:flex;align-items:center;justify-content:space-between}
.brand{font-weight:850;letter-spacing:.08em}
.brand span,.accent{color:var(--green)}
.navlinks{display:flex;gap:22px;color:var(--muted);font-size:.92rem}
.navlinks a:hover{color:var(--green)}
.hero{min-height:0;padding:66px 0 45px;display:grid;grid-template-columns:1.2fr .8fr;align-items:center;gap:30px}
.eyebrow{font-size:.76rem;font-weight:750;letter-spacing:.15em;text-transform:uppercase;color:var(--green)}
h1{font-size:clamp(2.8rem,7vw,5rem);line-height:1;letter-spacing:-.06em;margin:14px 0}
.gradient{background:linear-gradient(100deg,var(--green),var(--clay));background-clip:text;color:transparent}
.intro{max-width:560px;color:var(--muted);font-size:1.08rem}
.buttons{display:flex;gap:10px;margin-top:20px;flex-wrap:wrap}
.btn{display:inline-flex;align-items:center;justify-content:center;border:1px solid var(--line);border-radius:999px;padding:10px 16px;background:#ffffffb8;color:var(--ink);cursor:pointer;transition:transform .2s,border-color .2s}
.btn:hover{transform:translateY(-2px);border-color:var(--green)}
.btn.primary{background:#dce9df;border-color:#dce9df;color:#294335;font-weight:750}
.portrait-wrap{position:relative;justify-self:center;width:min(290px,72vw);aspect-ratio:1;border-radius:40% 40% 32% 32%;padding:8px;background:linear-gradient(145deg,#8eaf9a,#c9a58d);animation:float 5s ease-in-out infinite}
.portrait{width:100%;height:100%;overflow:hidden;border-radius:inherit;background:#e7eee8;display:grid;place-items:center}
.portrait img{width:100%;height:100%;object-fit:cover;display:none}
.initials{font-size:4.5rem;font-weight:850;color:#587260}
.orbit{position:absolute;inset:-15px;border:1px solid #718d7b55;border-radius:50%;animation:spin 22s linear infinite;pointer-events:none}
.photo-note{position:absolute;right:-14px;bottom:25px;background:white;border:1px solid var(--line);border-radius:11px;padding:7px 11px;font-size:.8rem;color:var(--green);box-shadow:var(--shadow)}
section.content{padding:36px 0}
.section-head{margin:0 0 18px;font-size:clamp(1.75rem,4vw,2.4rem);letter-spacing:-.04em}
.cards{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.card{border:1px solid #465b4a18;border-radius:18px;padding:20px;background:linear-gradient(145deg,#fff,#f8f9f6);box-shadow:var(--shadow)}
.card h3{margin:0 0 6px}
.card p{margin:0;color:var(--muted)}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.stat{padding:15px;border:1px solid var(--line);border-radius:15px;background:#ffffffb8}
.stat strong{display:block;color:var(--green);font-size:1.1rem}
.stat small{color:var(--muted)}
.chips{display:flex;flex-wrap:wrap;gap:9px}
.chip{padding:7px 13px;border:1px solid #d1ddd4;border-radius:999px;background:#eaf0eb;color:#45594b;transition:.2s}
.chip:hover{transform:translateY(-3px);border-color:var(--green)}
.timeline{display:grid;gap:10px}
.edu{display:grid;grid-template-columns:86px 1fr;gap:10px;align-items:start}
.year{font-weight:800;color:var(--green)}
.edu h3{margin:0}
.edu p{margin:2px 0 0;color:var(--muted)}
.interest-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.interest{min-height:100px;display:flex;justify-content:space-between;align-items:flex-end}
.interest .icon{font-size:1.5rem;color:var(--green)}
.interest h3{margin:0}
.contact{padding:22px;border:1px solid #d6dfd8;border-radius:18px;background:linear-gradient(115deg,#e2ece5,#f1e8df);display:flex;justify-content:space-between;align-items:center;gap:16px;flex-wrap:wrap}
.contact h2{margin:0;font-size:1.55rem}
.contact p{margin:3px 0 0;color:var(--muted)}
.reveal-contact{margin-top:10px}
.contact-list{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.contact-list a{padding:8px 12px;border:1px solid #aebbb2;border-radius:999px;background:#ffffff90;overflow-wrap:anywhere}
.contact-list a:hover{border-color:var(--green);background:#fff}
.footer{padding:25px 0 32px;color:var(--muted);display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap}
.editor{position:fixed;right:15px;bottom:15px;z-index:5}
.editor summary{cursor:pointer;list-style:none;background:#85a590;color:#1f3528;font-weight:800;border-radius:999px;padding:11px 15px;box-shadow:var(--shadow)}
.editor summary::-webkit-details-marker{display:none}
.formbox{position:absolute;right:0;bottom:55px;width:min(390px,calc(100vw - 30px));max-height:78vh;overflow:auto;background:#fff;border:1px solid var(--line);border-radius:17px;padding:16px;box-shadow:var(--shadow)}
.formbox h2{margin:0;font-size:1.15rem}
.formbox>p,.note{color:var(--muted);font-size:.82rem}
.formgrid{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.field{display:grid;gap:3px;font-size:.78rem;color:#53615a}
.field.full{grid-column:1/-1}
.field input{width:100%;min-width:0;padding:8px;border:1px solid #d1d9d3;border-radius:8px;background:#f8f9f7;color:var(--ink)}
.field input:focus{outline:2px solid var(--green)}
.formbuttons{display:flex;gap:8px;margin-top:12px}
.formbuttons button{flex:1}
.status{min-height:1.3em;margin:8px 0 0!important;color:#41674d!important;font-size:.8rem!important}
.reveal{opacity:0;transform:translateY(18px);transition:opacity .55s ease,transform .55s ease}
.reveal.visible{opacity:1;transform:none}
@keyframes float{50%{transform:translateY(-9px)}}
@keyframes spin{to{transform:rotate(360deg)}}
@media(max-width:700px){
  .navlinks{gap:12px}
  .navlinks a:nth-child(2),.navlinks a:nth-child(3){display:none}
  .hero{grid-template-columns:1fr;text-align:center;padding:42px 0 25px;gap:28px}
  .hero-copy{order:2}
  .portrait-wrap{order:1;width:215px}
  .intro{margin:auto}
  .buttons{justify-content:center}
  .cards{grid-template-columns:1fr}
  .interest-grid{grid-template-columns:1fr 1fr}
  .contact{align-items:flex-start}
}
@media(max-width:440px){
  .wrap{width:calc(100% - 26px)}
  section.content{padding:27px 0}
  .interest-grid{grid-template-columns:1fr 1fr}
  .edu{grid-template-columns:68px 1fr}
  .formgrid{grid-template-columns:1fr}
  .field.full{grid-column:auto}
  .contact{padding:17px}
}
@media(prefers-reduced-motion:reduce){
  *{scroll-behavior:auto!important;animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important}
  .reveal{opacity:1;transform:none}
}
</style>
</head>
<body>
<header class="nav">
  <div class="wrap navin">
    <a class="brand" href="#home">MY PORTFOLIO<span>.</span></a>
    <nav class="navlinks">
      <a href="#about">About</a><a href="#skills">Skills</a>
      <a href="#education">Education</a><a href="#contact">Contact</a>
    </nav>
  </div>
</header>

<main class="wrap" id="home">
  <section class="hero">
    <div class="hero-copy reveal">
      <div class="eyebrow" id="roleView"></div>
      <h1>Hello, I'm<br><span class="gradient" id="nameView"></span></h1>
      <p class="intro" id="introView"></p>
      <div class="buttons">
        <a class="btn primary" href="#contact">Get in touch ↗</a>
        <a class="btn" href="#about">About me ↓</a>
      </div>
    </div>
    <div class="portrait-wrap reveal">
      <div class="orbit"></div>
      <div class="portrait">
        <img id="photoView" alt="Profile photo">
        <span class="initials" id="initials"></span>
      </div>
      <div class="photo-note">A little about me ✦</div>
    </div>
  </section>

  <section class="content reveal" id="about">
    <div class="eyebrow">A little about me</div>
    <h2 class="section-head">My story</h2>
    <div class="cards">
      <article class="card"><p id="aboutView"></p></article>
      <div class="stats">
        <div class="stat"><strong id="studyView"></strong><small>Currently</small></div>
        <div class="stat"><strong id="cityView"></strong><small>Based in</small></div>
        <div class="stat"><strong id="favouriteView"></strong><small>Favourite skill</small></div>
        <div class="stat"><strong id="interestView"></strong><small>Favourite interest</small></div>
      </div>
    </div>
  </section>

  <section class="content reveal" id="skills">
    <div class="eyebrow">What I can do</div>
    <h2 class="section-head">Skills</h2>
    <div class="chips" id="skillsView"></div>
  </section>

  <section class="content reveal" id="education">
    <div class="eyebrow">My learning journey</div>
    <h2 class="section-head">Education</h2>
    <div class="timeline" id="educationView"></div>
  </section>

  <section class="content reveal" id="interests">
    <div class="eyebrow">Outside the classroom</div>
    <h2 class="section-head">Interests</h2>
    <div class="interest-grid" id="interestsView"></div>
  </section>

  <section class="content reveal" id="contact">
    <div class="contact">
      <div>
        <h2>Let’s connect.</h2>
        <p>Choose below to see my contact details and links.</p>
        <button class="btn reveal-contact" id="revealButton" type="button">Show contact details</button>
      </div>
      <div class="contact-list" id="contactLinks" hidden></div>
    </div>
  </section>
</main>

<footer class="wrap footer">
  <span id="footerView"></span>
  <span>Made with curiosity and code.</span>
</footer>

<details class="editor">
  <summary>✦ Edit portfolio</summary>
  <div class="formbox">
    <h2>Edit your details</h2>
    <p>Save downloads a personalized index.html. Replace the repo file with it and commit the change so your updates appear on every device.</p>
    <form id="editForm">
      <div class="formgrid">
        <label class="field">Full name<input name="name" required></label>
        <label class="field">Role / tagline<input name="role"></label>
        <label class="field full">Short introduction<input name="intro"></label>
        <label class="field full">About me<input name="about"></label>
        <label class="field">Phone number<input name="phone" type="tel"></label>
        <label class="field">Email<input name="email" type="email"></label>
        <label class="field">GitHub URL<input name="github" type="url"></label>
        <label class="field">LinkedIn URL<input name="linkedin" type="url"></label>
        <label class="field">10th school · year<input name="school10"></label>
        <label class="field">12th school · year<input name="school12"></label>
        <label class="field full">College · course · years<input name="college"></label>
        <label class="field full">Skills (comma separated)<input name="skills"></label>
        <label class="field full">Interests (comma separated)<input name="interests"></label>
        <label class="field full">Choose your photo<input id="photoPicker" type="file" accept="image/*"></label>
        <label class="field">City<input name="city"></label>
        <label class="field">Currently learning<input name="currentStudy"></label>
        <label class="field full">Favourite skill<input name="favouriteSkill"></label>
      </div>
      <div class="formbuttons">
        <button class="btn primary" type="submit">Save & download</button>
        <button class="btn" id="resetButton" type="button">Reset edits</button>
      </div>
      <p class="status" id="saveStatus" aria-live="polite"></p>
    </form>
    <p class="note">Your photo is compressed and included in the downloaded page. To publish changes, upload that file to GitHub as index.html and commit it.</p>
  </div>
</details>

<script id="profile-data" type="application/json">
{"name":"Your Name","role":"Student · Web Developer","intro":"I’m learning to build for the web, one idea at a time.","about":"I’m a student who loves learning, making things, and finding new ways to solve problems.","phone":"","email":"","github":"","linkedin":"","school10":"Your School · 2022","school12":"Your Higher Secondary School · 2024","college":"Your College · Your Course · 2025–2028","skills":["HTML","CSS","JavaScript","Git & GitHub"],"interests":["Reading","Design","Music"],"city":"Your city","currentStudy":"Learning","favouriteSkill":"Web","photo":""}
</script>

<script>
const $ = id => document.getElementById(id);
let profile = JSON.parse($("profile-data").textContent);

try {
  const saved = localStorage.getItem("studentPortfolio");
  if (saved) profile = { ...profile, ...JSON.parse(saved) };
} catch {}

const esc = text => String(text ?? "").replace(/[&<>"']/g, char => ({
  "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
}[char]));

function render(p) {
  $("nameView").textContent = p.name || "Your Name";
  $("footerView").textContent = p.name || "Your Name";
  $("roleView").textContent = p.role || "Student";
  $("introView").textContent = p.intro || "";
  $("aboutView").textContent = p.about || "";
  $("studyView").textContent = p.currentStudy || "Learning";
  $("cityView").textContent = p.city || "";
  $("favouriteView").textContent = p.favouriteSkill || "";
  $("interestView").textContent = (p.interests || [])[0] || "";
  $("initials").textContent = (p.name || "YN").split(/\s+/).slice(0, 2).map(x => x[0] || "").join("").toUpperCase();

  const img = $("photoView");
  if (p.photo) {
    img.src = p.photo;
    img.style.display = "block";
    $("initials").style.display = "none";
  } else {
    img.removeAttribute("src");
    img.style.display = "none";
    $("initials").style.display = "block";
  }

  $("skillsView").innerHTML = (p.skills || []).map(x => `<span class="chip">${esc(x)}</span>`).join("");

  const rows = [["10th", p.school10], ["12th", p.school12], ["College", p.college]];
  $("educationView").innerHTML = rows.map(([level, value]) => {
    const parts = (value || "").split("·");
    return `<article class="card edu"><div class="year">${level}</div><div><h3>${esc(parts[0])}</h3><p>${esc(parts.slice(1).join("·").trim())}</p></div></article>`;
  }).join("");

  const icons = ["✦", "◈", "♫", "✧", "◎", "❋"];
  $("interestsView").innerHTML = (p.interests || []).map((x, i) =>
    `<article class="card interest"><span class="icon">${icons[i % icons.length]}</span><h3>${esc(x)}</h3></article>`
  ).join("");

  const links = [];
  if (p.email) links.push(`<a target="_blank" rel="noopener" href="mailto:${encodeURIComponent(p.email)}">Email: ${esc(p.email)} ↗</a>`);
  if (p.phone) links.push(`<a target="_blank" rel="noopener" href="tel:${encodeURIComponent(p.phone.replace(/\s/g, ""))}">Phone: ${esc(p.phone)} ↗</a>`);

  for (const [label, url] of [["GitHub", p.github], ["LinkedIn", p.linkedin]]) {
    try {
      const link = new URL(url);
      if (["https:", "http:"].includes(link.protocol)) {
        links.push(`<a target="_blank" rel="noopener noreferrer" href="${esc(link.href)}">${label}: ${esc(link.host + link.pathname)} ↗</a>`);
      }
    } catch {}
  }

  $("contactLinks").innerHTML = links.join("") || "<span>No contact details added yet.</span>";
}

function fillForm() {
  const form = $("editForm");
  for (const key of ["name","role","intro","about","phone","email","github","linkedin","school10","school12","college","city","currentStudy","favouriteSkill"]) {
    form.elements[key].value = profile[key] || "";
  }
  form.elements.skills.value = (profile.skills || []).join(", ");
  form.elements.interests.value = (profile.interests || []).join(", ");
}

render(profile);
fillForm();

$("revealButton").addEventListener("click", () => {
  $("contactLinks").hidden = false;
  $("revealButton").hidden = true;
});

async function photoData(file) {
  const bitmap = await createImageBitmap(file);
  const scale = Math.min(1, 1200 / Math.max(bitmap.width, bitmap.height));
  const canvas = document.createElement("canvas");
  canvas.width = Math.round(bitmap.width * scale);
  canvas.height = Math.round(bitmap.height * scale);
  canvas.getContext("2d").drawImage(bitmap, 0, 0, canvas.width, canvas.height);
  bitmap.close();

  return await new Promise(resolve => canvas.toBlob(blob => {
    const reader = new FileReader();
    reader.onload = () => resolve(reader.result);
    reader.readAsDataURL(blob);
  }, "image/jpeg", .82));
}

$("photoPicker").addEventListener("change", async event => {
  const file = event.target.files[0];
  if (!file) return;
  try {
    profile.photo = await photoData(file);
    render(profile);
    $("saveStatus").textContent = "Photo ready. Click Save & download to include it.";
  } catch {
    $("saveStatus").textContent = "Could not read that photo. Try another image.";
  }
});

$("editForm").addEventListener("submit", event => {
  event.preventDefault();
  const data = new FormData(event.currentTarget);
  const updated = { ...profile };

  for (const key of ["name","role","intro","about","phone","email","github","linkedin","school10","school12","college","city","currentStudy","favouriteSkill"]) {
    updated[key] = String(data.get(key) || "").trim();
  }
  updated.skills = String(data.get("skills") || "").split(",").map(x => x.trim()).filter(Boolean);
  updated.interests = String(data.get("interests") || "").split(",").map(x => x.trim()).filter(Boolean);

  profile = updated;
  render(profile);
  try { localStorage.setItem("studentPortfolio", JSON.stringify(profile)); } catch {}

  const copy = document.documentElement.cloneNode(true);
  copy.querySelector("#profile-data").textContent = JSON.stringify(profile).replace(/</g, "\\u003c");

  const blob = new Blob(["<!doctype html>\n" + copy.outerHTML], { type: "text/html" });
  const link = document.createElement("a");
  link.href = URL.createObjectURL(blob);
  link.download = "index.html";
  link.click();
  setTimeout(() => URL.revokeObjectURL(link.href), 1000);

  $("saveStatus").textContent = "Saved in this browser and downloaded index.html. Upload it to your repo and commit to publish everywhere.";
});

$("resetButton").addEventListener("click", () => {
  try { localStorage.removeItem("studentPortfolio"); } catch {}
  location.reload();
});

if ("IntersectionObserver" in window) {
  const observer = new IntersectionObserver(entries => entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add("visible");
      observer.unobserve(entry.target);
    }
  }), { threshold: .1 });
  document.querySelectorAll(".reveal").forEach(element => observer.observe(element));
} else {
  document.querySelectorAll(".reveal").forEach(element => element.classList.add("visible"));
}
</script>
</body>
</html>
