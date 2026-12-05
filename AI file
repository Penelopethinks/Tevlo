
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tevlo</title>
<style>
:root{
  --ink:#20234d;
  --muted:#777c9d;
  --pink:#e9a8c5;
  --pink-soft:#f8e6ee;
  --blue:#dfe4f5;
  --blue-deep:#cbd4ed;
  --lavender:#f0edf8;
  --white:#fffdfd;
  --line:#e8e3ed;
  --shadow:0 12px 40px rgba(58,54,105,.08);
}
*{box-sizing:border-box}
body{
  margin:0;
  min-height:100vh;
  font-family:Inter,"Segoe UI",Arial,sans-serif;
  color:var(--ink);
  background:
    radial-gradient(ellipse at 12% 15%,#f9e8ef 0,transparent 35%),
    radial-gradient(ellipse at 90% 85%,#dfe4f8 0,transparent 38%),
    linear-gradient(135deg,#f5eff7,#e9eaf7);
}
button,input,textarea{font:inherit}
button{color:inherit;cursor:pointer}
.app{
  height:calc(100vh - 28px);
  min-height:620px;
  margin:14px;
  display:grid;
  grid-template-columns:218px 350px minmax(350px,1fr) 300px;
  border:1px solid rgba(255,255,255,.85);
  border-radius:28px;
  overflow:hidden;
  background:rgba(255,253,253,.72);
  box-shadow:0 20px 65px rgba(55,48,102,.13);
}
.panel{
  min-width:0;
  background:rgba(255,253,253,.72);
  border-right:1px solid var(--line);
}
.sidebar{
  display:flex;
  flex-direction:column;
  padding:30px 17px 20px;
  background:linear-gradient(165deg,#fbf2f6,#f5f0fa);
}
.logo{
  font-family:Georgia,serif;
  font-size:54px;
  letter-spacing:-3px;
  font-weight:400;
  text-align:center;
  margin:22px 0 54px;
  position:relative;
}
.logo:after{
  content:"";
  position:absolute;
  width:125px;height:42px;
  border-top:2px solid #e6a4c2;
  border-radius:50%;
  transform:rotate(-20deg);
  left:35px;top:-4px;
}
.logo span{color:#d88caf}
.nav{display:grid;gap:9px}
.nav button{
  display:flex;
  align-items:center;
  gap:16px;
  border:0;
  border-radius:17px;
  background:transparent;
  padding:15px 17px;
  font-size:16px;
  text-align:left;
  transition:.2s;
}
.nav button:hover,.nav button.active{
  background:linear-gradient(110deg,#dfe4f5,#f2e4ef);
}
.nav-icon{
  width:25px;
  font-size:20px;
  text-align:center;
}
.side-profile{
  margin-top:auto;
  text-align:center;
  padding:20px 5px 4px;
}
.avatar{
  width:52px;height:52px;
  border-radius:50%;
  background:linear-gradient(135deg,#e7d8ee,#dce6f5);
  display:flex;
  align-items:center;
  justify-content:center;
  overflow:hidden;
  flex-shrink:0;
  color:#777493;
  font-size:20px;
  font-weight:600;
}
.avatar.large{width:92px;height:92px;font-size:30px}
.avatar img{width:100%;height:100%;object-fit:cover}
.online-dot{
  width:11px;height:11px;
  background:#72c99d;
  border:2px solid white;
  border-radius:50%;
  display:inline-block;
}
.side-profile .avatar{margin:0 auto 10px}
.side-profile strong{display:block;font-size:17px}
.handle{color:var(--muted);font-size:13px;margin-top:4px}
.small-button{
  margin-top:17px;
  border:1px solid #e8d9e5;
  border-radius:30px;
  padding:11px 25px;
  width:100%;
  background:linear-gradient(110deg,#e2e5f4,#f8e2eb);
}
.chats{
  display:flex;
  flex-direction:column;
  background:rgba(255,252,253,.76);
}
.chat-search{
  padding:23px 18px 13px;
  display:flex;
  gap:10px;
  align-items:center;
}
.search-wrap{
  flex:1;
  min-width:0;
  background:#f3eff5;
  border-radius:28px;
  padding:13px 16px;
  display:flex;
  align-items:center;
  gap:10px;
}
.search-wrap input{
  min-width:0;width:100%;
  background:transparent;border:0;outline:0;
  color:var(--ink);
}
.round-button{
  width:46px;height:46px;
  border-radius:50%;
  border:1px solid var(--line);
  background:#fffafa;
  font-size:22px;
  box-shadow:0 3px 10px rgba(30,30,70,.04);
}
.filters{
  display:flex;
  gap:5px;
  padding:5px 17px 14px;
}
.filters button{
  flex:1;
  border:0;
  background:transparent;
  padding:10px;
  border-radius:25px;
}
.filters button.active{background:var(--blue)}
.chat-list{
  overflow-y:auto;
  flex:1;
  padding:0 9px 15px;
}
.conversation{
  width:100%;
  border:0;
  display:flex;
  align-items:center;
  gap:13px;
  text-align:left;
  padding:14px 12px;
  border-radius:20px;
  background:transparent;
  margin-bottom:4px;
}
.conversation:hover,.conversation.active{
  background:linear-gradient(110deg,#f8e6ed,#f2edf7);
}
.conversation .avatar{width:60px;height:60px}
.conversation-info{min-width:0;flex:1}
.conversation-top{
  display:flex;
  justify-content:space-between;
  gap:5px;
  align-items:center;
}
.conversation-top strong{font-size:16px}
.time{font-size:12px;color:var(--muted);white-space:nowrap}
.preview{
  font-size:14px;
  color:#6e7191;
  margin-top:6px;
  white-space:nowrap;
  overflow:hidden;
  text-overflow:ellipsis;
}
.unread{
  background:#dfa0bd;
  color:white;
  border-radius:50%;
  min-width:22px;height:22px;
  display:grid;place-items:center;
  font-size:12px;
}
.chat-area{
  display:flex;
  flex-direction:column;
  min-width:0;
  background:rgba(255,253,253,.68);
}
.chat-header{
  min-height:96px;
  padding:17px 20px;
  display:flex;
  align-items:center;
  gap:14px;
  border-bottom:1px solid var(--line);
}
.chat-heading{flex:1;min-width:0}
.chat-heading strong{font-size:21px}
.chat-heading p{margin:5px 0 0;color:var(--muted);font-size:14px}
.header-actions{display:flex;gap:8px;align-items:center}
.header-actions button{
  width:40px;height:40px;border-radius:50%;
  border:1px solid var(--line);background:#fff;
}
.messages{
  flex:1;
  overflow-y:auto;
  padding:24px 22px;
  display:flex;
  flex-direction:column;
  gap:17px;
}
.date-divider{
  align-self:center;
  background:#efedf6;
  padding:8px 30px;
  border-radius:30px;
  color:#676b8c;
  font-size:13px;
  margin-bottom:5px;
}
.empty-state{
  margin:auto;
  text-align:center;
  max-width:330px;
  padding:30px;
  color:var(--muted);
}
.empty-state .empty-icon{font-size:44px;margin-bottom:14px}
.empty-state h2{color:var(--ink);font-size:21px}
.message-row{
  display:flex;
  gap:10px;
  align-items:flex-end;
  max-width:85%;
}
.message-row.mine{align-self:flex-end;flex-direction:row-reverse}
.message-row .avatar{width:42px;height:42px}
.message-content{min-width:0}
.sender{font-size:13px;color:#c4779c;margin:0 0 5px 4px}
.bubble{
  padding:13px 17px;
  border-radius:21px 21px 21px 6px;
  background:#f0edf4;
  line-height:1.5;
  overflow-wrap:anywhere;
}
.mine .bubble{
  background:linear-gradient(110deg,#f8dfe9,#f3dce9);
  border-radius:21px 21px 6px 21px;
}
.message-meta{
  color:var(--muted);
  font-size:11px;
  margin:5px 5px 0;
}
.mine .message-meta{text-align:right}
.composer{
  display:flex;
  align-items:center;
  gap:11px;
  padding:14px 18px;
  border-top:1px solid var(--line);
  background:rgba(255,252,253,.92);
}
.composer input{
  flex:1;min-width:0;
  padding:17px 20px;
  border:1px solid #e4ddea;
  border-radius:30px;
  outline:0;
  background:#fff;
}
.composer input:focus{border-color:#d8a7c3}
.send-button{
  width:52px;height:52px;
  border:0;border-radius:50%;
  background:linear-gradient(135deg,#e5a4c4,#d78eb6);
  color:white;font-size:22px;
}
.profile-panel{
  overflow-y:auto;
  padding:25px 14px;
  background:linear-gradient(165deg,#f9eef3,#f0eff8);
  border:0;
}
.cover{
  height:135px;
  border-radius:23px;
  background:linear-gradient(135deg,#e9c9dc,#d6dff2);
  position:relative;
  overflow:visible;
  margin-bottom:53px;
}
.cover img{width:100%;height:100%;object-fit:cover;border-radius:23px}
.profile-main{text-align:center;margin-top:-94px;position:relative}
.profile-main .avatar{
  width:105px;height:105px;
  margin:0 auto 10px;
  border:4px solid white;
  box-shadow:var(--shadow);
}
.profile-main h2{font-size:21px;margin:5px 0}
.profile-bio{
  margin:20px 0 12px;
  padding:16px;
  border-radius:20px;
  text-align:center;
  line-height:1.5;
  background:rgba(247,232,240,.75);
}
.edit-button{
  width:100%;
  border:0;
  border-radius:30px;
  padding:14px;
  background:linear-gradient(110deg,#dfe4f5,#f5dce9);
  margin-bottom:15px;
}
.info-card{
  padding:17px;
  background:rgba(255,255,255,.65);
  border:1px solid #eee7ef;
  border-radius:21px;
  margin-bottom:13px;
}
.info-card h3{margin:0 0 15px;font-size:17px}
.info-line{margin:12px 0}
.info-line span{display:block;color:var(--muted);font-size:13px;margin-bottom:3px}
.info-line strong{font-size:14px;font-weight:500}
.quick-action{
  display:flex;align-items:center;gap:12px;
  padding:8px 0;
  font-size:14px;
  cursor:pointer;
}
.page-view{
  display:none;
  position:absolute;
  inset:0;
  background:#fffafb;
  z-index:5;
  padding:30px;
  overflow:auto;
}
.page-view.visible{display:block}
.page-view h1{font-size:27px}
.page-view input,.page-view textarea{
  width:100%;padding:13px;border:1px solid var(--line);
  border-radius:13px;margin:7px 0 15px;
}
.page-view textarea{min-height:90px;resize:vertical}
.page-view button.primary{
  background:linear-gradient(110deg,#dfe4f5,#f4dce9);
  border:0;border-radius:25px;padding:13px 22px;
}
.page-row{
  display:flex;align-items:center;justify-content:space-between;
  border-bottom:1px solid var(--line);
  padding:17px 0;gap:15px;
}
.page-row p{margin:5px 0;color:var(--muted);font-size:13px}
.back-button{border:0;background:#f0edf6;padding:10px 16px;border-radius:20px}
.mobile-back{display:none}
@media(max-width:1200px){
  .app{grid-template-columns:190px 300px minmax(300px,1fr)}
  .profile-panel{display:none}
}
@media(max-width:850px){
  .app{grid-template-columns:75px 280px minmax(280px,1fr)}
  .sidebar{padding:20px 8px}
  .logo{font-size:0;margin:15px 0 45px}
  .logo:before{content:"T";font:40px Georgia}
  .logo:after{display:none}
  .nav button{justify-content:center;padding:14px 5px;font-size:0}
  .nav-icon{font-size:22px}
  .side-profile .handle,.side-profile strong,.side-profile .small-button{display:none}
  .side-profile .avatar{width:42px;height:42px}
}
@media(max-width:650px){
  .app{margin:0;height:100vh;min-height:0;border-radius:0;grid-template-columns:1fr}
  .sidebar{display:none}
  .chats{display:flex}
  .chat-area{display:none}
  .app.show-chat .chats{display:none}
  .app.show-chat .chat-area{display:flex}
  .mobile-back{display:block}
  .chat-header{min-height:78px;padding:12px}
  .messages{padding:16px 12px}
  .message-row{max-width:94%}
  .composer{padding:10px}
  .composer input{padding:14px}
}
</style>
</head>
<body>
<div class="app" id="app">

  <aside class="sidebar panel">
    <div class="logo">Tevlo<span>✦</span></div>
    <nav class="nav">
      <button class="active" data-page="messages"><span class="nav-icon">◯</span>Messages</button>
      <button data-page="friends"><span class="nav-icon">♟</span>Friends</button>
      <button data-page="discover"><span class="nav-icon">◎</span>Discover</button>
      <button data-page="calls"><span class="nav-icon">☎</span>Calls & Video</button>
      <button data-page="profile"><span class="nav-icon">♙</span>Profile</button>
      <button data-page="settings"><span class="nav-icon">⚙</span>Settings</button>
    </nav>
    <div class="side-profile">
      <div class="avatar" id="sideAvatar">P</div>
      <strong id="sideName">Your name</strong>
      <div class="handle" id="sideHandle">@username</div>
      <button class="small-button" data-page="profile">Edit Profile</button>
    </div>
  </aside>

  <section class="chats panel">
    <div class="chat-search">
      <div class="search-wrap">
        <span>⌕</span>
        <input id="search" placeholder="Search chats..." aria-label="Search chats">
      </div>
      <button class="round-button" id="newChat" title="New conversation">↗</button>
    </div>
    <div class="filters">
      <button class="active" data-filter="all">All</button>
      <button data-filter="direct">Direct</button>
      <button data-filter="groups">Groups</button>
    </div>
    <div class="chat-list" id="chatList">
      <div class="empty-state">
        <div class="empty-icon">♡</div>
        <h2>Your conversations</h2>
        <p>Your chats will appear here when you connect with people on Tevlo.</p>
      </div>
    </div>
  </section>

  <main class="chat-area panel">
    <header class="chat-header">
      <button class="round-button mobile-back" id="backToChats">‹</button>
      <div class="avatar" id="chatAvatar">♡</div>
      <div class="chat-heading">
        <strong id="chatTitle">Welcome to Tevlo</strong>
        <p id="chatSubtitle">Your messages, all in one place</p>
      </div>
      <div class="header-actions">
        <button title="Call" id="callButton">☎</button>
        <button title="Video call" id="videoButton">▣</button>
        <button title="More options" id="moreButton">···</button>
      </div>
    </header>
    <div class="messages" id="messages">
      <div class="empty-state">
        <div class="empty-icon">♡</div>
        <h2>A little space for connection</h2>
        <p>Select a conversation to see your messages. When someone joins Tevlo, you can start chatting here.</p>
      </div>
    </div>
    <form class="composer" id="messageForm">
      <button class="round-button" type="button" id="attachButton">＋</button>
      <input id="messageInput" placeholder="Type a message..." autocomplete="off" disabled>
      <button class="round-button" type="button" id="emojiButton">☺</button>
      <button class="send-button" type="submit" disabled id="sendButton">➤</button>
    </form>
  </main>

  <aside class="profile-panel panel">
    <div class="cover" id="profileCover"></div>
    <div class="profile-main">
      <div class="avatar large" id="profileAvatar">P</div>
      <h2 id="profileName">Your name</h2>
      <div class="handle" id="profileHandle">@username</div>
      <div style="margin-top:8px;font-size:13px"><span class="online-dot"></span> Online</div>
    </div>
    <div class="profile-bio" id="profileBio">Dream big, create more, and be kind ♡</div>
    <button class="edit-button" data-page="profile">Edit Profile</button>
    <div class="info-card">
      <h3>About Me　›</h3>
      <div class="info-line"><span>Display Name</span><strong id="aboutName">Your name</strong></div>
      <div class="info-line"><span>Username</span><strong id="aboutHandle">@username</strong></div>
      <div class="info-line"><span>Bio</span><strong id="aboutBio">Add a little about yourself.</strong></div>
      <div class="info-line"><span>Birthday</span><strong id="aboutBirthday">Not added</strong></div>
    </div>
    <div class="info-card">
      <h3>Quick Actions</h3>
      <div class="quick-action" data-page="profile">▧　Change Photo</div>
      <div class="quick-action" data-page="profile">▧　Change Cover</div>
      <div class="quick-action" data-page="settings">◷　View Activity</div>
      <div class="quick-action" data-page="settings">♙　Privacy Settings</div>
    </div>
  </aside>

  <section class="page-view" id="pageView">
    <button class="back-button" id="closePage">← Back</button>
    <div id="pageContent"></div>
  </section>
</div>

<script>
const $ = id => document.getElementById(id);
const STORE = "tevlo_clean_v1";

let state = JSON.parse(localStorage.getItem(STORE) || "null") || {
  profile:{
    name:"",username:"",bio:"",birthday:"",photo:"",cover:""
  },
  conversations:[],
  settings:{
    notifications:true,
    sounds:true,
    readReceipts:true,
    onlineStatus:true,
    privateAccount:false,
    messageRequests:true,
    darkMode:false
  }
};

let activeId = null;
let filter = "all";
let currentPage = "messages";

function save(){
  localStorage.setItem(STORE,JSON.stringify(state));
}
function initials(name){
  return (name || "?").trim().charAt(0).toUpperCase();
}
function avatarHTML(person,sizeClass=""){
  const photo=person?.photo;
  if(photo) return `<div class="avatar ${sizeClass}"><img src="${photo}" alt=""></div>`;
  return `<div class="avatar ${sizeClass}">${initials(person?.name)}</div>`;
}
function currentConversation(){
  return state.conversations.find(c=>c.id===activeId);
}
function renderProfile(){
  const p=state.profile;
  $("sideAvatar").innerHTML=p.photo?`<img src="${p.photo}">`:initials(p.name);
  $("profileAvatar").innerHTML=p.photo?`<img src="${p.photo}">`:initials(p.name);
  $("sideName").textContent=p.name||"Your name";
  $("sideHandle").textContent=p.username?"@"+p.username:"@username";
  $("profileName").textContent=p.name||"Your name";
  $("profileHandle").textContent=p.username?"@"+p.username:"@username";
  $("aboutName").textContent=p.name||"Not added";
  $("aboutHandle").textContent=p.username?"@"+p.username:"Not added";
  $("aboutBio").textContent=p.bio||"Not added";
  $("aboutBirthday").textContent=p.birthday||"Not added";
  $("profileBio").textContent=p.bio||"Add a little about yourself ♡";
  $("profileCover").innerHTML=p.cover?`<img src="${p.cover}" alt="Profile cover">`:"";
}
function renderChats(){
  const query=$("search").value.toLowerCase();
  const items=state.conversations.filter(c=>{
    const matchesFilter=filter==="all"||
      (filter==="groups"&&c.type==="group")||
      (filter==="direct"&&c.type!=="group");
    const matchesSearch=(c.name+" "+(c.lastMessage||"")).toLowerCase().includes(query);
    return matchesFilter&&matchesSearch;
  });
  if(!items.length){
    $("chatList").innerHTML=`<div class="empty-state">
      <div class="empty-icon">♡</div>
      <h2>${query?"No results":"No conversations yet"}</h2>
      <p>${query?"Try another search.":"When you connect with people, your conversations will appear here."}</p>
    </div>`;
    return;
  }
  $("chatList").innerHTML=items.map(c=>`
    <button class="conversation ${c.id===activeId?"active":""}" data-id="${c.id}">
      ${avatarHTML(c)}
      <div class="conversation-info">
        <div class="conversation-top">
          <strong>${escapeHTML(c.name)}</strong>
          <span class="time">${escapeHTML(c.time||"")}</span>
        </div>
        <div class="preview">${escapeHTML(c.lastMessage||"Start a conversation")}</div>
      </div>
    </button>`).join("");
  document.querySelectorAll(".conversation").forEach(button=>{
    button.addEventListener("click",()=>openConversation(button.dataset.id));
  });
}
function escapeHTML(s){
  return String(s??"").replace(/[&<>"']/g,ch=>({
    "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
  }[ch]));
}
function openConversation(id){
  activeId=id;
  renderChats();
  renderMessages();
  $("app").classList.add("show-chat");
  $("messageInput").disabled=false;
  $("sendButton").disabled=false;
}
function renderMessages(){
  const c=currentConversation();
  if(!c){
    $("chatAvatar").textContent="♡";
    $("chatTitle").textContent="Welcome to Tevlo";
    $("chatSubtitle").textContent="Your messages, all in one place";
    $("messages").innerHTML=`<div class="empty-state">
      <div class="empty-icon">♡</div><h2>A little space for connection</h2>
      <p>Select a conversation to see your messages.</p></div>`;
    return;
  }
  $("chatAvatar").innerHTML=c.photo?`<img src="${c.photo}">`:initials(c.name);
  $("chatTitle").textContent=c.name;
  $("chatSubtitle").textContent=c.type==="group"?"Group conversation":"Conversation";
  if(!c.messages?.length){
    $("messages").innerHTML=`<div class="empty-state">
      <div class="empty-icon">♡</div><h2>Say hello</h2>
      <p>This is the beginning of your conversation with ${escapeHTML(c.name)}.</p></div>`;
    return;
  }
  $("messages").innerHTML=c.messages.map(m=>`
    <div class="message-row ${m.mine?"mine":""}">
      ${m.mine?"":avatarHTML(c)}
      <div class="message-content">
        ${m.mine?"":`<div class="sender">${escapeHTML(m.sender||c.name)}</div>`}
        <div class="bubble">${escapeHTML(m.text)}</div>
        <div class="message-meta">${escapeHTML(m.time||"")}${m.mine?"　✓✓":""}</div>
      </div>
    </div>`).join("");
  $("messages").scrollTop=$("messages").scrollHeight;
}
function addConversation(name,type="direct",username=""){
  name=name.trim();
  if(!name)return;
  const id="chat_"+Date.now();
  state.conversations.unshift({
    id,name,type,username,photo:"",
    lastMessage:"",time:"Now",messages:[]
  });
  save();
  renderChats();
  openConversation(id);
}
$("messageForm").addEventListener("submit",e=>{
  e.preventDefault();
  const text=$("messageInput").value.trim();
  const c=currentConversation();
  if(!text||!c)return;
  const now=new Date();
  c.messages.push({
    text,mine:true,sender:state.profile.name||"You",
    time:now.toLocaleTimeString([],{hour:"numeric",minute:"2-digit"})
  });
  c.lastMessage=text;
  c.time="Now";
  save();
  $("messageInput").value="";
  renderMessages();
  renderChats();
});
$("search").addEventListener("input",renderChats);
document.querySelectorAll("[data-filter]").forEach(button=>{
  button.addEventListener("click",()=>{
    filter=button.dataset.filter;
    document.querySelectorAll("[data-filter]").forEach(b=>b.classList.toggle("active",b===button));
    renderChats();
  });
});
$("newChat").addEventListener("click",()=>{
  showPage("newchat");
});
$("backToChats").addEventListener("click",()=>{
  $("app").classList.remove("show-chat");
});
$("emojiButton").addEventListener("click",()=>{
  $("messageInput").value+=" ♡";
  $("messageInput").focus();
});
$("attachButton").addEventListener("click",()=>{
  alert("Photo sharing can be connected when Tevlo has shared storage.");
});
$("callButton").addEventListener("click",()=>{
  alert("Calling needs a live calling service connected to Tevlo.");
});
$("videoButton").addEventListener("click",()=>{
  alert("Video calling needs a live calling service connected to Tevlo.");
});
$("moreButton").addEventListener("click",()=>{
  alert("Conversation options will appear here.");
});

function showPage(page){
  currentPage=page;
  $("pageView").classList.add("visible");
  $("pageContent").innerHTML="";
  document.querySelectorAll(".nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===page));
  const p=state.profile;
  if(page==="profile"){
    $("pageContent").innerHTML=`
      <h1>Your Profile</h1>
      <p>Make your Tevlo profile feel like you.</p>
      <label>Display name</label><input id="editName" value="${escapeHTML(p.name)}" placeholder="Your display name">
      <label>Username</label><input id="editUsername" value="${escapeHTML(p.username)}" placeholder="Your username">
      <label>Bio</label><textarea id="editBio" placeholder="Write a little about yourself">${escapeHTML(p.bio)}</textarea>
      <label>Birthday</label><input id="editBirthday" value="${escapeHTML(p.birthday)}" placeholder="Your birthday">
      <label>Profile photo URL</label><input id="editPhoto" value="${escapeHTML(p.photo)}" placeholder="Image URL">
      <label>Cover photo URL</label><input id="editCover" value="${escapeHTML(p.cover)}" placeholder="Image URL">
      <button class="primary" id="saveProfile">Save Profile</button>`;
    $("saveProfile").onclick=()=>{
      p.name=$("editName").value.trim();
      p.username=$("editUsername").value.trim().replace(/^@/,"");
      p.bio=$("editBio").value.trim();
      p.birthday=$("editBirthday").value.trim();
      p.photo=$("editPhoto").value.trim();
      p.cover=$("editCover").value.trim();
      save();renderProfile();$("pageView").classList.remove("visible");
    };
  }else if(page==="settings"){
    const settings=[
      ["notifications","Notifications","Receive message notifications"],
      ["sounds","Sounds","Play notification sounds"],
      ["readReceipts","Read receipts","Show when messages are read"],
      ["onlineStatus","Online status","Show when you are online"],
      ["privateAccount","Private account","Limit who can view your profile"],
      ["messageRequests","Message requests","Allow requests from new people"],
      ["darkMode","Dark appearance","Use a darker interface"]
    ];
    $("pageContent").innerHTML=`<h1>Settings</h1><p>Make Tevlo work the way you like.</p>`+
      settings.map(([key,title,desc])=>`
      <div class="page-row"><div><strong>${title}</strong><p>${desc}</p></div>
      <input type="checkbox" data-setting="${key}" ${state.settings[key]?"checked":""} style="width:22px;height:22px"></div>`).join("")+
      `<h3>Account</h3><div class="page-row"><div><strong>Username</strong><p>@${escapeHTML(p.username||"not set")}</p></div></div>
      <div class="page-row"><div><strong>Local data</strong><p>Your information is saved in this browser.</p></div></div>`;
    document.querySelectorAll("[data-setting]").forEach(input=>{
      input.onchange=()=>{
        state.settings[input.dataset.setting]=input.checked;
        save();
      };
    });
  }else if(page==="newchat"){
    $("pageContent").innerHTML=`
      <h1>New Conversation</h1>
      <p>Start a conversation with someone who has joined Tevlo.</p>
      <label>Person's display name</label><input id="newPerson" placeholder="Display name">
      <label>Username (optional)</label><input id="newUsername" placeholder="@username">
      <button class="primary" id="createConversation">Create Conversation</button>
      <p style="margin-top:20px;color:var(--muted)">This creates a conversation on this device. A shared account system is needed to find and message other people's accounts.</p>`;
    $("createConversation").onclick=()=>{
      const name=$("newPerson").value.trim();
      if(!name){$("newPerson").focus();return;}
      const username=$("newUsername").value.trim().replace(/^@/,"");
      $("pageView").classList.remove("visible");
      addConversation(name,"direct",username);
    };
  }else{
    const titles={
      friends:["Friends","Your Tevlo friends will appear here when you connect accounts."],
      discover:["Discover","Find people and communities after connecting Tevlo's account system."],
      calls:["Calls & Video","Your calling history and incoming calls will appear here when calling is connected."]
    };
    const [title,description]=titles[page]||["Tevlo",""];
    $("pageContent").innerHTML=`<h1>${title}</h1><div class="empty-state"><div class="empty-icon">♡</div><h2>${title}</h2><p>${description}</p></div>`;
  }
}
document.querySelectorAll("[data-page]").forEach(button=>{
  button.addEventListener("click",()=>showPage(button.dataset.page));
});
$("closePage").addEventListener("click",()=>{
  $("pageView").classList.remove("visible");
  document.querySelectorAll(".nav button").forEach(b=>b.classList.toggle("active",b.dataset.page==="messages"));
});
document.querySelectorAll(".quick-action").forEach(item=>{
  item.addEventListener("click",()=>showPage(item.dataset.page));
});

renderProfile();
renderChats();
renderMessages();
</script>
</body>
</html>
