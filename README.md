// Two additional scenarios use the devices already drawn in the office.
scenes.push(
  {
    intro: 'The internet service is offline. Predict whether a laptop can still print on its own floor.',
    route: ['laptop', 'studio', 'printer', 'studio', 'laptop'],
    reply: 3,
    words: [
      'The laptop prepares a print job. The printer address belongs to the same local subnet, so the laptop sends a frame for the printer.',
      'The studio switch forwards the frame to the printer port. The local cable path is available even while the internet is offline.',
      'The printer accepts the job and sends a status response toward the laptop.',
      'The laptop receives confirmation. The successful test tells us this local path is working.'
    ]
  },
  {
    intro: 'The studio uplink is disconnected. Predict how far a request for a downstairs file can travel.',
    route: ['laptop', 'studio'],
    reply: Infinity,
    stop: 'The request stops at the studio switch. Its uplink to the core is disconnected, so the request never reaches the firewall or the server.',
    words: [
      'The server is on another VLAN. The laptop sends a frame for its gateway, and the studio switch receives it over the working local cable.'
    ]
  }
);
get('scene').add(new Option('Internet outage → local printing'));
get('scene').add(new Option('Broken uplink → shared file'));

const controls = document.querySelector('.controls');
const mode = document.createElement('select');
mode.id = 'playback-mode';
mode.setAttribute('aria-label', 'Playback mode');
mode.add(new Option('Step-by-step', 'manual'));
mode.add(new Option('Play continuously', 'auto'));
controls.insertBefore(mode, get('play'));

function addButton(id, label, before) {
  const button = document.createElement('button');
  button.id = id;
  button.textContent = label;
  controls.insertBefore(button, before);
  return button;
}

const previous = addButton('previous', '← Previous hop', get('step'));
const replay = addButton('replay-hop', '↻ Replay hop', get('restart'));
get('step').textContent = 'Next hop →';

const explanation = document.createElement('p');
explanation.style.margin = '8px 0 0';
explanation.style.color = '#a9e6f3';
get('description').after(explanation);

const packet = get('packet');
const paper = get('page');
const travelMs = 1500;
const readingMs = 4800;
let hop = -1;
let elapsed = 0;
let phase = 'ready'; // ready, moving, reading, finished
let running = false;
let lastTime = 0;
let frame = 0;

function currentScene() {
  return scenes[get('scene').selectedIndex];
}

function learningPoint(from, to, isReply) {
  if (to === 'printer')
    return 'Look at the path: the frame stays upstairs. The router is outside this exchange.';
  if (to === 'ap')
    return 'The access point receives the wireless frame and bridges the traffic onto the wired network.';
  if (to === 'firewall' && get('scene').selectedIndex === 2)
    return 'Wi-Fi association succeeded. Permission to reach a private server is a separate decision.';
  if (from === 'firewall')
    return 'After routing, the next Ethernet frame belongs to the outgoing VLAN.';
  if (to === 'firewall')
    return 'The gateway is where routing and the access policy are applied.';
  if (to === 'server')
    return 'The forward path is complete. The server still needs a working return path.';
  if (isReply)
    return 'Follow the green marker. This is traffic returning toward the original device.';
  if (to === 'core')
    return 'The uplink carries traffic between floors. The destination VLAN determines where it goes next.';
  return 'The switch receives a local frame and selects the next port using the destination MAC address.';
}

function updateButtons() {
  const last = currentScene().words.length - 1;
  previous.disabled = hop <= 0;
  replay.disabled = hop < 0;
  get('step').disabled = hop >= last;
  get('play').textContent = running ? 'Ⅱ Pause'
    : phase === 'finished' ? '↻ Play scene again'
    : phase === 'moving' ? '▶ Resume hop'
    : phase === 'reading' && mode.value === 'auto' ? '▶ Continue'
    : phase === 'reading' ? '↻ Play this hop'
    : '▶ Play';
}

function pause() {
  running = false;
  cancelAnimationFrame(frame);
  updateButtons();
}

function clearDrawing() {
  document.querySelectorAll('.used,.return').forEach(path =>
    path.classList.remove('used', 'return'));
  document.querySelectorAll('.device.active,.device.denied').forEach(device =>
    device.classList.remove('active', 'denied'));
  paper.setAttribute('visibility', 'hidden');
  packet.setAttribute('visibility', 'hidden');
}

function resetScene() {
  pause();
  hop = -1;
  elapsed = 0;
  phase = 'ready';
  clearDrawing();

  // Mark the physical fault before the learner starts the scene.
  const uplink = cables['studio-core'].path;
  if (currentScene().stop) {
    uplink.style.stroke = '#ff7373';
    uplink.style.strokeDasharray = '8 6';
  } else {
    uplink.style.stroke = '';
    uplink.style.strokeDasharray = '';
  }

  get('stage').textContent = 'Ready · ' + currentScene().words.length + ' hops';
  get('description').textContent = currentScene().intro;
  explanation.textContent = 'Choose Play to begin. You can pause or revisit any hop.';
  updateButtons();
}

function positionPacket(progress) {
  const scene = currentScene();
  const from = scene.route[hop];
  const to = scene.route[hop + 1];
  const segment = cables[from + '-' + to];
  const fraction = segment.reverse ? 1 - progress : progress;
  const point = segment.path.getPointAtLength(segment.path.getTotalLength() * fraction);
  packet.setAttribute('cx', point.x);
  packet.setAttribute('cy', point.y);
}

function showHop(index) {
  pause();
  clearDrawing();
  const scene = currentScene();
  hop = index;
  elapsed = 0;
  phase = 'moving';

  const from = scene.route[hop];
  const to = scene.route[hop + 1];
  const isReply = hop + 1 >= scene.reply;
  const segment = cables[from + '-' + to];

  get('dev-' + from).classList.add('active');
  segment.path.classList.add('used');
  segment.path.classList.toggle('return', isReply);

  packet.setAttribute('visibility', 'visible');
  packet.setAttribute('fill', isReply ? '#8be7b2' : '#17d9f9');
  positionPacket(0);

  get('stage').textContent =
    'Hop ' + (hop + 1) + ' of ' + scene.words.length +
    ' · ' + nodes[from][3] + ' → ' + nodes[to][3];
  get('description').textContent = scene.words[hop];
  explanation.textContent = learningPoint(from, to, isReply);
  updateButtons();
}

function arrive() {
  const scene = currentScene();
  const to = scene.route[hop + 1];
  const last = hop === scene.words.length - 1;
  get('dev-' + to).classList.add('active');

  if (to === 'printer') {
    paper.setAttribute('x', 421);
    paper.setAttribute('y', 125);
    paper.setAttribute('visibility', 'visible');
  }

  if (last) {
    phase = 'finished';
    const denied = get('scene').selectedIndex === 2;
    if (scene.stop || denied) {
      packet.setAttribute('fill', '#ff7373');
      get('dev-' + to).classList.add('denied');
    }
    get('stage').textContent = scene.stop ? 'Stopped · Studio uplink down'
      : denied ? 'Blocked · Guest access policy'
      : 'Complete · Reply delivered';
    if (scene.stop) explanation.textContent = scene.stop;
    pause();
    return;
  }

  phase = 'reading';
  elapsed = 0;
  if (mode.value === 'manual') pause();
}

function tick(now) {
  if (!running) return;
  elapsed += Math.min(now - lastTime, 100);
  lastTime = now;

  if (phase === 'moving') {
    const progress = Math.min(elapsed / travelMs, 1);
    positionPacket(progress);
    if (progress >= 1) arrive();
  } else if (phase === 'reading' && elapsed >= readingMs) {
    showHop(hop + 1);
    startClock();
    return;
  }

  if (running) frame = requestAnimationFrame(tick);
}

function startClock() {
  running = true;
  lastTime = performance.now();
  updateButtons();
  frame = requestAnimationFrame(tick);
}

function visitHop(index) {
  showHop(index);
  startClock();
}

get('play').onclick = () => {
  if (running) { pause(); return; }
  if (phase === 'ready' || phase === 'finished') {
    visitHop(0);
  } else if (phase === 'reading' && mode.value === 'manual') {
    visitHop(hop);
  } else {
    startClock();
  }
};

previous.onclick = () => visitHop(Math.max(0, hop - 1));
replay.onclick = () => visitHop(Math.max(0, hop));
get('step').onclick = () => {
  const next = hop + 1;
  if (next < currentScene().words.length) visitHop(next);
};
get('restart').onclick = resetScene;
get('scene').onchange = resetScene;
mode.onchange = () => {
  pause();
  updateButtons();
};
resetScene();
