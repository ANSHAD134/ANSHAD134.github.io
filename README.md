<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Anshad CK, Embedded Systems Engineer</title>
<meta name="description" content="Embedded systems engineer in Kerala, India. ESP32, STM32 and PIC firmware, 4G LTE hardware and KiCad PCB design.">
<meta property="og:title" content="Anshad CK, Embedded Systems Engineer">
<meta property="og:description" content="Firmware and hardware for connected machines, from schematic to tested board.">
<meta property="og:type" content="website">
<meta name="theme-color" content="#0E4B3C">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@62..125,400..800&display=swap" rel="stylesheet">
<style>
:root {
  --mask: #0E4B3C;
  --mask-light: #1B6351;
  --gold: #F0C35A;
  --silk: #F7FBF9;
  --page: #F1F5F3;
  --ink: #14271F;
  --muted: #4A5E56;
  --line: #C3D0CA;
  --link: #0B5C46;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  font-family: Archivo, "Helvetica Neue", Arial, sans-serif;
  font-size: 1.0625rem;
  line-height: 1.6;
  color: var(--ink);
  background: var(--page);
}
a { color: var(--link); text-underline-offset: 0.2em; }
a:hover { text-decoration-thickness: 2px; }
:focus-visible { outline: 3px solid var(--gold); outline-offset: 3px; }
main :focus-visible { outline-color: var(--link); }
ul, ol { list-style: none; }
.wrap { width: min(1120px, 100% - 2.5rem); margin-inline: auto; }
.skip { position: absolute; left: -999px; }
.skip:focus { left: 1rem; top: 1rem; background: #fff; padding: 0.5rem 1rem; z-index: 2; }

h1, h2, h3 { line-height: 1.1; text-wrap: balance; }
h1 { font-size: clamp(3rem, 10vw, 7rem); font-weight: 750; font-stretch: 120%; letter-spacing: -0.035em; line-height: 0.95; }
h2 { font-size: clamp(1.9rem, 4vw, 2.75rem); font-weight: 700; font-stretch: 115%; letter-spacing: -0.02em; }
h3 { font-size: 1.4rem; font-weight: 700; font-stretch: 108%; }

/* Hero */
.hero { background: var(--mask); color: var(--silk); padding-block: 1.5rem 3rem; }
.hero a { color: var(--silk); }
.nav { display: flex; flex-wrap: wrap; gap: 0.5rem 1.75rem; margin-bottom: clamp(3rem, 8vw, 5.5rem); }
.nav a { text-decoration: none; padding-block: 0.35rem; }
.nav a:hover { text-decoration: underline; }
.intro { display: grid; grid-template-columns: 7fr 5fr; gap: 2rem 3rem; align-items: end; }
.intro p { font-size: 1.2rem; max-width: 36ch; }
.actions { display: flex; flex-wrap: wrap; align-items: center; gap: 0.75rem 1.5rem; margin-top: 1.5rem; }
.hero .button { background: var(--gold); color: var(--ink); font-weight: 650; text-decoration: none; padding: 0.7rem 1.25rem; border-radius: 4px; }
.hero .button:hover { background: #FFD982; }

/* Phase-angle demo */
.demo { margin-top: clamp(2.5rem, 6vw, 4.5rem); }
.demo svg { display: block; width: 100%; height: clamp(170px, 24vw, 270px); }
.demo path, .demo line { fill: none; vector-effect: non-scaling-stroke; }
.axis { stroke: var(--mask-light); stroke-width: 1.5; }
.mains { stroke: #6FA695; stroke-width: 1.5; stroke-dasharray: 5 5; }
.load { stroke: var(--gold); stroke-width: 4; stroke-linejoin: round; }
.controls { display: grid; grid-template-columns: 5fr 2fr 2fr; gap: 1.25rem 2.5rem; align-items: end; margin-top: 1rem; }
.controls label { display: flex; justify-content: space-between; font-weight: 600; }
.controls input { width: 100%; height: 2rem; accent-color: var(--gold); cursor: pointer; }
.reading { display: block; }
.reading b { display: block; font-size: 1.7rem; font-stretch: 110%; font-variant-numeric: tabular-nums; line-height: 1.2; }
.demo figcaption { margin-top: 1.25rem; max-width: 70ch; color: #CFE2DB; }

/* Sections */
section { padding-block: clamp(3.5rem, 8vw, 6rem) 0; }
.lead { margin-top: 0.9rem; max-width: 62ch; color: var(--muted); }
.job { display: grid; grid-template-columns: 5fr 7fr; gap: 1.25rem 3.5rem; padding-block: 2.5rem; border-bottom: 1px solid var(--line); }
.job:last-child { border-bottom: 0; }
.job .summary { margin-top: 0.75rem; color: var(--muted); }
.points { display: grid; gap: 0.65rem; }
.points li { padding-left: 1.25rem; position: relative; max-width: 68ch; }
.points li::before { content: ""; position: absolute; left: 0; top: 0.62em; width: 0.45rem; height: 0.45rem; border-radius: 50%; background: #B98A1E; }

/* Signal path */
.path { display: flex; margin-bottom: 1.5rem; }
.path li { flex: 1 1 0; display: flex; align-items: center; font-size: 0.95rem; line-height: 1.25; font-weight: 600; }
.path li + li::before { content: ""; flex: 0 0 1.1rem; height: 2px; background: var(--mask); }
.path span { flex: 1; align-self: stretch; display: grid; place-items: center; text-align: center; min-height: 3.6rem; padding: 0.5rem; border: 2px solid var(--mask); border-radius: 3px; background: #fff; }
.path .core { background: var(--mask); color: var(--silk); }

.specs { display: grid; grid-template-columns: repeat(4, auto); gap: 1rem 2rem; justify-content: space-between; margin-bottom: 1.5rem; }
.specs dt { font-size: 0.95rem; color: var(--muted); }
.specs dd { font-weight: 700; }
.photo { margin-bottom: 1.5rem; }
.photo img { display: block; width: 100%; border-radius: 4px; }

/* Projects */
.projects { margin-top: 2rem; display: grid; grid-template-columns: 1fr 1fr; gap: 2.75rem 3.5rem; }
.projects .wide { grid-column: 1 / -1; background: #fff; padding: clamp(1.5rem, 4vw, 2.5rem); border-left: 6px solid #B98A1E; }
.projects p { margin-top: 0.6rem; max-width: 65ch; }
.projects .tech { color: var(--muted); margin-top: 0.25rem; }
.links { display: flex; flex-wrap: wrap; gap: 0.4rem 1.5rem; margin-top: 0.8rem; font-weight: 600; }

/* Skills and background */
.skills { margin-top: 2rem; }
.skills div { display: grid; grid-template-columns: 3fr 9fr; gap: 0.25rem 2rem; padding-block: 0.85rem; border-top: 1px solid var(--line); }
.skills dt { font-weight: 700; }
.history { margin-top: 2rem; display: grid; gap: 2rem; }
.history li { display: grid; grid-template-columns: 3fr 9fr; gap: 0.25rem 2rem; }
.history time, .history .when { color: var(--muted); }
.history p { max-width: 65ch; }

/* Contact */
footer { background: var(--mask); color: var(--silk); margin-top: clamp(4rem, 9vw, 7rem); padding-block: clamp(3rem, 7vw, 5rem); }
footer a { color: var(--silk); }
footer p { margin-top: 0.9rem; max-width: 55ch; }
footer .mail { display: inline-block; margin-top: 1.5rem; font-size: clamp(1.2rem, 4.2vw, 2.4rem); font-weight: 650; font-stretch: 110%; color: var(--gold); overflow-wrap: anywhere; }
footer ul { display: flex; flex-wrap: wrap; gap: 0.5rem 2rem; margin-top: 1.5rem; }

@media (max-width: 800px) {
  .intro, .job, .projects { grid-template-columns: 1fr; }
  .controls { grid-template-columns: 1fr 1fr; }
  .controls > :first-child { grid-column: 1 / -1; }
  .specs { grid-template-columns: 1fr 1fr; justify-content: start; }
  .skills div, .history li { grid-template-columns: 1fr; }
}
@media (max-width: 560px) {
  .path { flex-direction: column; }
  .path li { flex-direction: column; align-items: stretch; }
  .path li + li::before { flex: 0 0 0.8rem; width: 2px; align-self: center; }
  .path span { min-height: 2.8rem; }
}
@media (prefers-reduced-motion: reduce) { html { scroll-behavior: auto; } }
@media print {
  .nav, .demo, .actions { display: none; }
  body, .hero, footer { background: #fff; color: #000; }
  .hero a, footer a, footer .mail { color: #000; }
  .job, .projects li, .history li { break-inside: avoid; }
  section { padding-top: 1.5rem; }
}
</style>
</head>
<body>
<a class="skip" href="#work">Skip to work</a>

<header class="hero">
  <div class="wrap">
    <nav class="nav" aria-label="Main">
      <a href="#work">Work</a>
      <a href="#projects">Projects</a>
      <a href="#skills">Skills</a>
      <a href="#background">Background</a>
      <a href="#contact">Contact</a>
    </nav>

    <div class="intro">
      <h1>Anshad CK</h1>
      <div>
        <p>Embedded systems engineer. I build connected machine controllers, from the schematic and PCB to the firmware and the bench test.</p>
        <div class="actions">
          <a class="button" href="mailto:anshadck1020@gmail.com">Email me</a>
          <a href="Anshad_CK_Resume.pdf">Resume (PDF)</a>
          <a href="https://github.com/ANSHAD134">GitHub</a>
          <a href="https://linkedin.com/in/anshad-ck">LinkedIn</a>
        </div>
      </div>
    </div>

    <figure class="demo">
      <svg viewBox="0 0 1000 260" preserveAspectRatio="none" role="img" aria-label="AC mains waveform showing the part of each half cycle delivered to the motor">
        <line class="axis" x1="0" y1="130" x2="1000" y2="130"/>
        <path class="mains" id="mains"/>
        <path class="load" id="load"/>
      </svg>
      <div class="controls">
        <div>
          <label for="angle"><span>TRIAC firing angle</span><output id="angleOut" for="angle">70°</output></label>
          <input id="angle" type="range" min="10" max="170" value="70">
        </div>
        <span class="reading"><b id="delay">3.9 ms</b>delay after zero cross</span>
        <span class="reading"><b id="power">71%</b>power to the load</span>
      </div>
      <figcaption>Drag the slider to fire the TRIAC earlier or later in each half cycle. I used this method to control AC motor speed on a PIC18F4520. The figures here assume 50 Hz mains and a simple resistive load.</figcaption>
    </figure>
  </div>
</header>

<main>
  <section id="work">
    <div class="wrap">
      <h2>Work at Capitanse Technology</h2>
      <p class="lead">From March to November 2026 I worked as an Embedded and IoT Engineer, developing IoT control products across hardware and firmware.</p>

      <article class="job">
        <div>
          <h3>Car wash controller</h3>
          <p class="summary">An ESP32 controller that takes jobs from a server, runs the wash and recovers after a power cut. I brought it to the testing stage.</p>
        </div>
        <div>
          <ol class="path" aria-label="Signal path">
            <li><span>Server</span></li>
            <li><span>4G LTE or Wi-Fi</span></li>
            <li><span class="core">ESP32</span></li>
            <li><span>3 relays</span></li>
          </ol>
          <ul class="points">
            <li>Receives jobs over HTTP APIs on 4G LTE, falls back to Wi-Fi and reports live status to the server.</li>
            <li>Stores job state in EEPROM, so an interrupted cycle resumes when power returns. Status syncs once 4G reconnects.</li>
            <li>Shows the remaining time on TM1637 countdown displays, with pause buttons.</li>
          </ul>
        </div>
      </article>

      <article class="job">
        <div>
          <h3>4G LTE board</h3>
          <p class="summary">A custom cellular board designed in KiCad. It was fabricated, tested and confirmed fully working.</p>
        </div>
        <div>
          <!-- Add images/lte-board.jpg to show a photo. Without it, this block removes itself. -->
          <figure class="photo"><img src="images/lte-board.jpg" alt="Assembled 4G LTE board based on the SIMCom A7670C" onerror="this.parentNode.remove()"></figure>
          <dl class="specs">
            <div><dt>Module</dt><dd>SIMCom A7670C</dd></div>
            <div><dt>Layers</dt><dd>2</dd></div>
            <div><dt>Interface</dt><dd>UART</dd></div>
            <div><dt>Status</dt><dd>Fully working</dd></div>
          </dl>
          <ul class="points">
            <li>Covered the full design: schematic, footprint, power supply, UART, SIM circuit and PCB layout.</li>
            <li>Also developed schematics and layouts for ESP32 and PIC relay controller boards, including component selection.</li>
            <li>Verified signals and traced hardware and firmware faults with an oscilloscope and multimeter.</li>
          </ul>
        </div>
      </article>

      <article class="job">
        <div>
          <h3>Washing machine controller</h3>
          <p class="summary">PIC18F4520 firmware for wash control, linked to an ESP32 for server communication.</p>
        </div>
        <div>
          <ol class="path" aria-label="Signal path">
            <li><span>Server</span></li>
            <li><span>ESP32</span></li>
            <li><span class="core">PIC18F4520</span></li>
            <li><span>Lock, valve, pump</span></li>
          </ol>
          <ul class="points">
            <li>Reads the water level and controls the door lock, inlet valve and drain pump through relays.</li>
            <li>Connects to the ESP32 over UART, so server commands can start and stop the machine.</li>
          </ul>
        </div>
      </article>

      <article class="job">
        <div>
          <h3>AC motor speed control</h3>
          <p class="summary">Closed-loop control on a PIC18F4520. The demo at the top of this page shows the firing principle.</p>
        </div>
        <div>
          <ol class="path" aria-label="Signal path">
            <li><span>Zero-cross detector</span></li>
            <li><span class="core">PIC18F4520</span></li>
            <li><span>TRIAC</span></li>
            <li><span>AC motor</span></li>
          </ol>
          <ul class="points">
            <li>Times each TRIAC pulse from the mains zero crossing to set the power delivered to the motor.</li>
            <li>Uses tachometer feedback to the PIC to close the speed loop.</li>
          </ul>
        </div>
      </article>
    </div>
  </section>

  <section id="projects">
    <div class="wrap">
      <h2>Projects you can inspect</h2>
      <ul class="projects">
        <li class="wide">
          <h3>Remote patient monitoring system</h3>
          <p class="tech">ESP32, FreeRTOS, MQTT</p>
          <p>Sensor, display and cloud tasks run concurrently and exchange data through FreeRTOS queues. Readings go to the cloud over MQTT and to a local OLED. The system also controls a servo-based bed and detects Wi-Fi faults.</p>
          <p class="links">
            <a href="https://wokwi.com/projects/458821253678168065">Run the simulation</a>
            <a href="https://drive.google.com/drive/folders/1GdDAIaFtgaVBqi5J5G6LxtSflH-_DCVO?usp=sharing">See files and demo</a>
          </p>
        </li>
        <li>
          <h3>Power-aware embedded system</h3>
          <p class="tech">STM32, register-level C</p>
          <p>A low-power system that sleeps in STOP mode, wakes on an external interrupt and reconfigures its clocks. It reads an LM35 through the ADC and sends debug output over UART, without HAL.</p>
          <p class="links"><a href="https://github.com/ANSHAD134/STM32-Notes/tree/main/Project">View the low-power code</a></p>
        </li>
        <li>
          <h3>BMP280 I2C driver</h3>
          <p class="tech">AVR, Embedded C</p>
          <p>An I2C driver written from scratch to read temperature and pressure, with live values on a 16x2 LCD.</p>
          <p class="links"><a href="https://github.com/ANSHAD134/Embedded-system-files/tree/main/Assignment/BMP280_I2C%20Program">View the driver code</a></p>
        </li>
        <li>
          <h3>Audio amplifier PCB</h3>
          <p class="tech">KiCad, analog design</p>
          <p>A dual-stage amplifier with LM833 op-amps and a TIP41/TIP42 push-pull output on a ±12 V supply. The design includes schematic, routing, ground plane and DRC/ERC checks.</p>
          <p class="links"><a href="https://github.com/ANSHAD134/PCB-Files/tree/main/amplifier">View the PCB files</a></p>
        </li>
        <li>
          <h3>Automated cooling system</h3>
          <p class="tech">AVR, Embedded C</p>
          <p>Reads temperature from an LM35 and changes fan speed at set thresholds using Timer0 Fast PWM.</p>
          <p class="links"><a href="https://github.com/ANSHAD134/STM32-Notes/tree/main/AVR%20Assignment/(10)Automated_Cooling_System_Using_LM35">View the cooling code</a></p>
        </li>
      </ul>
    </div>
  </section>

  <section id="skills">
    <div class="wrap">
      <h2>Skills</h2>
      <dl class="skills">
        <div><dt>Languages</dt><dd>C, Embedded C, C++</dd></div>
        <div><dt>Microcontrollers</dt><dd>ESP32, STM32 (ARM Cortex-M), PIC18F4520, AVR</dd></div>
        <div><dt>Firmware</dt><dd>Bare-metal programming, device drivers, FreeRTOS, STM32 HAL (I2C, SPI)</dd></div>
        <div><dt>Interfaces and peripherals</dt><dd>UART, SPI, I2C, CAN, GPIO, ADC, PWM, timers</dd></div>
        <div><dt>Connectivity</dt><dd>4G LTE, GSM, Wi-Fi, MQTT, HTTP/HTTPS, REST APIs</dd></div>
        <div><dt>Hardware</dt><dd>Schematic design, PCB layout in KiCad, component selection, board bring-up, relay drivers, TRIAC control</dd></div>
        <div><dt>Debugging and lab</dt><dd>SWD (ST-Link), JTAG, oscilloscope, multimeter, soldering, perfboard prototyping</dd></div>
        <div><dt>Tools</dt><dd>STM32CubeIDE, STM32CubeMX, Keil uVision, MPLAB X IDE, Microchip Studio, VS Code, Arduino IDE, Git, Wokwi</dd></div>
      </dl>
    </div>
  </section>

  <section id="background">
    <div class="wrap">
      <h2>Background</h2>
      <ul class="history">
        <li>
          <span class="when">Mar 2026 to Nov 2026</span>
          <div><h3>Embedded and IoT Engineer</h3><p>Capitanse Technology Private Limited</p></div>
        </li>
        <li>
          <span class="when">Aug 2025 to Jul 2026</span>
          <div><h3>Embedded Software Engineer Trainee</h3><p>Entri. Wrote register-level drivers and bare-metal firmware for STM32, AVR and ESP32. Interfaced modules over UART, SPI, I2C and CAN.</p></div>
        </li>
        <li>
          <span class="when">Jul 2021 to Mar 2025</span>
          <div><h3>B.Tech, Mechatronics Engineering</h3><p>MGM College of Engineering, APJ Abdul Kalam Technological University</p></div>
        </li>
        <li>
          <span class="when">Certificates</span>
          <div><p>Embedded Systems Program and Live Project, Entri Elevate<br>IoT Engineer Internship, Elevance Skills<br>PCB Design, Simplilearn</p></div>
        </li>
      </ul>
    </div>
  </section>
</main>

<footer id="contact">
  <div class="wrap">
    <h2>Need an embedded engineer?</h2>
    <p>Email me about firmware, board design or connected products. I am based in Kerala, India.</p>
    <a class="mail" href="mailto:anshadck1020@gmail.com">anshadck1020@gmail.com</a>
    <ul>
      <li><a href="tel:+917736090873">+91 77360 90873</a></li>
      <li><a href="https://linkedin.com/in/anshad-ck">LinkedIn</a></li>
      <li><a href="https://github.com/ANSHAD134">GitHub</a></li>
    </ul>
  </div>
</footer>

<script>
(function () {
  var W = 1000, MID = 130, AMP = 112, HALVES = 4, STEP = 2;
  var slider = document.getElementById('angle');
  var $ = function (id) { return document.getElementById(id); };

  function point(deg) {
    var x = deg / (HALVES * 180) * W;
    var y = MID - AMP * Math.sin(deg * Math.PI / 180);
    return x.toFixed(1) + ' ' + y.toFixed(1);
  }

  var mains = 'M' + point(0);
  for (var d = STEP; d <= HALVES * 180; d += STEP) mains += 'L' + point(d);
  $('mains').setAttribute('d', mains);

  function draw(angle) {
    var path = 'M0 ' + MID;
    for (var h = 0; h < HALVES; h++) {
      var start = h * 180;
      path += 'L' + ((start + angle) / (HALVES * 180) * W).toFixed(1) + ' ' + MID;
      for (var a = angle; a < 180; a += STEP) path += 'L' + point(start + a);
      path += 'L' + point(start + 180);
    }
    $('load').setAttribute('d', path);

    var r = angle * Math.PI / 180;
    var power = 1 - r / Math.PI + Math.sin(2 * r) / (2 * Math.PI);
    $('angleOut').textContent = Math.round(angle) + '°';
    $('delay').textContent = (angle / 18).toFixed(1) + ' ms';
    $('power').textContent = Math.round(power * 100) + '%';
  }

  var touched = false;
  slider.addEventListener('input', function () {
    touched = true;
    draw(Number(slider.value));
  });

  var target = 70;
  slider.value = target;
  draw(target);

  if (!window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    var begin = null;
    requestAnimationFrame(function sweep(now) {
      if (touched) return;
      if (begin === null) begin = now;
      var t = Math.min((now - begin) / 1400, 1);
      var angle = target + 95 * Math.pow(1 - t, 3);
      slider.value = angle;
      draw(angle);
      if (t < 1) requestAnimationFrame(sweep);
    });
  }
})();
</script>
</body>
</html>
