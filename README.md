<p align="center">
  <a href="./hero-mosaic.svg" target="_blank" rel="noopener noreferrer">
    <img src="./hero-mosaic.svg" alt="Saumy Chaurasia — Interactive Mosaic Hero" width="100%" />
  </a>
</p>

<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="500" viewBox="0 0 1200 500" role="img" aria-labelledby="hero-title hero-desc">
  <title id="hero-title">Saumy Chaurasia — Interactive Mosaic Hero</title>
  <desc id="hero-desc">B.Tech CSE student at SRMCEM building full-stack web apps, AI-assisted tools, and offline-first software.</desc>

  <defs>
    <radialGradient id="portrait-glow" cx="50%" cy="42%" r="36%">
      <stop offset="0%" stop-color="#1E3A8A" stop-opacity="0.24"/>
      <stop offset="55%" stop-color="#0F172A" stop-opacity="0.10"/>
      <stop offset="100%" stop-color="#0B0F19" stop-opacity="0"/>
    </radialGradient>

    <linearGradient id="bottom-vignette" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#0B0F19" stop-opacity="0"/>
      <stop offset="55%" stop-color="#0B0F19" stop-opacity="0.72"/>
      <stop offset="100%" stop-color="#0B0F19" stop-opacity="0.98"/>
    </linearGradient>

    <linearGradient id="btn-glass" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#FFFFFF" stop-opacity="0.22"/>
      <stop offset="50%" stop-color="#FFFFFF" stop-opacity="0.10"/>
      <stop offset="100%" stop-color="#FFFFFF" stop-opacity="0.16"/>
    </linearGradient>

    <linearGradient id="btn-glass-hover" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#FFFFFF" stop-opacity="0.32"/>
      <stop offset="50%" stop-color="#93C5FD" stop-opacity="0.18"/>
      <stop offset="100%" stop-color="#FFFFFF" stop-opacity="0.24"/>
    </linearGradient>

    <linearGradient id="btn-sheen" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#FFFFFF" stop-opacity="0"/>
      <stop offset="50%" stop-color="#FFFFFF" stop-opacity="0.85"/>
      <stop offset="100%" stop-color="#FFFFFF" stop-opacity="0"/>
    </linearGradient>
  </defs>

  <style>
    .bg {
      fill: #0B0F19;
    }
    .font-ui {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }
    .font-display {
      font-family: Georgia, "Times New Roman", Times, serif;
      font-style: italic;
      font-weight: 500;
    }
    .font-mono {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    /* Background stars: static by default, smooth drift & glow on hover */
    .s {
      transform-box: fill-box;
      transform-origin: center;
      transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.35s ease, fill 0.35s ease;
    }
    svg:hover .s0 { transform: translate(-5px, -4px) scale(1.25); opacity: 0.78; }
    svg:hover .s1 { transform: translate(6px, -5px) scale(1.25); opacity: 0.78; }
    svg:hover .s2 { transform: translate(-5px, 6px) scale(1.25); opacity: 0.78; }
    svg:hover .s3 { transform: translate(5px, 5px) scale(1.25); opacity: 0.78; }
    .stars .s:hover {
      fill: #93C5FD;
      opacity: 1;
      transform: scale(2.4);
    }

    /* Portrait mosaic tiles: static by default, cursor cluster repulsion on hover */
    .c {
      cursor: crosshair;
    }
    .c .t {
      transform-box: fill-box;
      transform-origin: center;
      transition: transform 0.32s cubic-bezier(0.22, 1, 0.36, 1), filter 0.25s ease, opacity 0.25s ease;
    }
    .c:hover .d0 { transform: translate(-11px, -10px) scale(1.1); }
    .c:hover .d1 { transform: translate(11px, -10px) scale(1.1); }
    .c:hover .d2 { transform: translate(-11px, 10px) scale(1.1); }
    .c:hover .d3 { transform: translate(11px, 10px) scale(1.1); }
    .c:hover .d4 { transform: translate(0px, -12px) scale(1.12); }
    .c:hover .d5 { transform: translate(0px, 12px) scale(1.12); }
    .c:hover .d6 { transform: translate(-12px, 0px) scale(1.12); }
    .c:hover .d7 { transform: translate(12px, 0px) scale(1.12); }
    .c .t:hover {
      opacity: 1;
      filter: brightness(1.38) drop-shadow(0 0 6px rgba(147, 197, 253, 0.65));
    }

    /* Frosted Explore button: hover-only lift and arrow nudge */
    .btn {
      cursor: pointer;
      transform-box: fill-box;
      transform-origin: center;
      transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .btn-bg {
      fill: url(#btn-glass);
      stroke: rgba(255, 255, 255, 0.45);
      stroke-width: 1.25;
      transition: stroke 0.22s ease, fill 0.22s ease;
    }
    .btn-rim {
      fill: none;
      stroke: rgba(255, 255, 255, 0.25);
      stroke-width: 1;
      transition: stroke 0.22s ease;
    }
    .btn-arrow {
      transform-box: fill-box;
      transform-origin: center;
      transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .btn:hover {
      transform: translateY(-2px);
    }
    .btn:hover .btn-bg {
      fill: url(#btn-glass-hover);
      stroke: rgba(255, 255, 255, 0.85);
    }
    .btn:hover .btn-rim {
      stroke: rgba(147, 197, 253, 0.6);
    }
    .btn:hover .btn-arrow {
      transform: translateY(3px);
    }

    /* Display title subtle hover crispness */
    .hero-name {
      transition: fill 0.25s ease, letter-spacing 0.3s ease;
    }
    .hero-name:hover {
      fill: #FFFFFF;
    }
  </style>

  <!-- Base Dark Canvas & Subtle Depth Glow -->
  <rect class="bg" x="0" y="0" width="1200" height="500"/>
  <rect x="0" y="0" width="1200" height="500" fill="url(#portrait-glow)"/>

  <!-- Background Particle Dots -->
  <g class="stars">
    <rect class="s s0" x="36" y="399" width="2.3" height="2.3" fill="#c8beb0" opacity="0.50"/><rect class="s s1" x="1059" y="301" width="2.3" height="2.3" fill="#e0e0e0" opacity="0.38"/><rect class="s s2" x="25" y="116" width="2.9" height="2.9" fill="#c8beb0" opacity="0.32"/><rect class="s s0" x="230" y="113" width="2.8" height="2.8" fill="#fff6e8" opacity="0.40"/><rect class="s s1" x="1127" y="145" width="2.2" height="2.2" fill="#dcd2c4" opacity="0.22"/><rect class="s s2" x="1060" y="220" width="2.1" height="2.1" fill="#ececec" opacity="0.33"/><rect class="s s3" x="44" y="219" width="2.4" height="2.4" fill="#e9dfd1" opacity="0.29"/><rect class="s s0" x="117" y="98" width="2.9" height="2.9" fill="#ececec" opacity="0.39"/><rect class="s s1" x="950" y="338" width="3.8" height="3.8" fill="#e0d6c8" opacity="0.45"/><rect class="s s3" x="728" y="447" width="2.9" height="2.9" fill="#e0d6c8" opacity="0.42"/><rect class="s s0" x="186" y="215" width="3.6" height="3.6" fill="#cfc5b7" opacity="0.44"/><rect class="s s2" x="552" y="359" width="2.4" height="2.4" fill="#fef4e6" opacity="0.58"/><rect class="s s3" x="191" y="354" width="3.5" height="3.5" fill="#e5dbcd" opacity="0.39"/><rect class="s s0" x="999" y="326" width="2.5" height="2.5" fill="#f8eee0" opacity="0.21"/><rect class="s s1" x="924" y="261" width="2.5" height="2.5" fill="#cac0b2" opacity="0.23"/><rect class="s s2" x="1121" y="62" width="2.0" height="2.0" fill="#cacaca" opacity="0.44"/><rect class="s s3" x="27" y="205" width="3.0" height="3.0" fill="#c4c4c4" opacity="0.28"/><rect class="s s1" x="390" y="224" width="2.9" height="2.9" fill="#f0f0f0" opacity="0.52"/><rect class="s s0" x="778" y="73" width="1.8" height="1.8" fill="#f0f0f0" opacity="0.21"/><rect class="s s1" x="1140" y="353" width="3.7" height="3.7" fill="#d6d6d6" opacity="0.52"/><rect class="s s2" x="1174" y="440" width="3.6" height="3.6" fill="#d4cabc" opacity="0.30"/><rect class="s s3" x="103" y="253" width="3.9" height="3.9" fill="#cacaca" opacity="0.23"/><rect class="s s0" x="806" y="247" width="3.1" height="3.1" fill="#ccc2b4" opacity="0.26"/><rect class="s s1" x="495" y="451" width="2.9" height="2.9" fill="#b4b4b4" opacity="0.33"/><rect class="s s3" x="168" y="330" width="2.6" height="2.6" fill="#f6f6f6" opacity="0.50"/><rect class="s s0" x="1104" y="254" width="2.3" height="2.3" fill="#eeeeee" opacity="0.44"/><rect class="s s2" x="296" y="396" width="1.8" height="1.8" fill="#d9cfc1" opacity="0.46"/><rect class="s s3" x="111" y="346" width="2.5" height="2.5" fill="#e3e3e3" opacity="0.46"/><rect class="s s0" x="313" y="364" width="3.2" height="3.2" fill="#bfbfbf" opacity="0.59"/><rect class="s s1" x="114" y="222" width="3.4" height="3.4" fill="#b4b4b4" opacity="0.21"/><rect class="s s2" x="1151" y="446" width="2.6" height="2.6" fill="#e5dbcd" opacity="0.54"/><rect class="s s3" x="961" y="41" width="2.1" height="2.1" fill="#e9e9e9" opacity="0.52"/><rect class="s s0" x="359" y="263" width="2.0" height="2.0" fill="#fef4e6" opacity="0.47"/><rect class="s s1" x="261" y="376" width="3.0" height="3.0" fill="#dcdcdc" opacity="0.41"/><rect class="s s2" x="742" y="418" width="2.8" height="2.8" fill="#bababa" opacity="0.49"/><rect class="s s3" x="815" y="414" width="3.6" height="3.6" fill="#d5d5d5" opacity="0.58"/><rect class="s s0" x="322" y="64" width="2.1" height="2.1" fill="#f0e6d8" opacity="0.33"/><rect class="s s1" x="179" y="62" width="3.1" height="3.1" fill="#faf0e2" opacity="0.40"/><rect class="s s2" x="273" y="370" width="3.6" height="3.6" fill="#c9c9c9" opacity="0.22"/><rect class="s s3" x="940" y="95" width="3.9" height="3.9" fill="#cfcfcf" opacity="0.40"/><rect class="s s0" x="594" y="419" width="2.8" height="2.8" fill="#c4c4c4" opacity="0.59"/><rect class="s s3" x="1084" y="243" width="2.6" height="2.6" fill="#f6ecde" opacity="0.55"/><rect class="s s0" x="294" y="432" width="2.7" height="2.7" fill="#e5e5e5" opacity="0.21"/><rect class="s s1" x="979" y="125" width="2.5" height="2.5" fill="#b8b8b8" opacity="0.43"/><rect class="s s2" x="370" y="446" width="2.8" height="2.8" fill="#c5c5c5" opacity="0.40"/><rect class="s s3" x="612" y="408" width="3.7" height="3.7" fill="#f5ebdd" opacity="0.56"/><rect class="s s0" x="430" y="290" width="3.0" height="3.0" fill="#dadada" opacity="0.47"/><rect class="s s1" x="196" y="412" width="2.8" height="2.8" fill="#e9e9e9" opacity="0.28"/><rect class="s s2" x="806" y="24" width="3.0" height="3.0" fill="#cdcdcd" opacity="0.26"/><rect class="s s3" x="904" y="413" width="2.4" height="2.4" fill="#bbbbbb" opacity="0.25"/><rect class="s s0" x="411" y="233" width="1.9" height="1.9" fill="#d3d3d3" opacity="0.47"/><rect class="s s2" x="805" y="37" width="2.0" height="2.0" fill="#f6f6f6" opacity="0.38"/><rect class="s s3" x="339" y="251" width="2.7" height="2.7" fill="#e6dcce" opacity="0.40"/>
  </g>

  <!-- Mosaic Portrait Silhouette -->
  <g id="mosaic-portrait">
    <g class="c"><rect class="t d1" x="571" y="16" width="12" height="12" fill="#6c6862" opacity="0.65"/><rect class="t d7" x="557" y="31" width="12" height="12" fill="#585450"/><rect class="t d7" x="571" y="31" width="12" height="12" fill="#5c5854"/><rect class="t d2" x="542" y="45" width="12" height="12" fill="#4f4c47"/><rect class="t d5" x="557" y="45" width="12" height="12" fill="#403d3a"/><rect class="t d3" x="571" y="45" width="12" height="12" fill="#52453f"/></g>
    <g class="c"><rect class="t d0" x="586" y="16" width="12" height="12" fill="#625f58" opacity="0.83"/><rect class="t d4" x="600" y="16" width="12" height="12" fill="#56544d" opacity="0.75"/><rect class="t d6" x="586" y="31" width="12" height="12" fill="#4c4946"/><rect class="t d7" x="600" y="31" width="12" height="12" fill="#44413e"/><rect class="t d7" x="615" y="31" width="12" height="12" fill="#42403d"/><rect class="t d2" x="586" y="45" width="12" height="12" fill="#614b40"/><rect class="t d5" x="600" y="45" width="12" height="12" fill="#654c40"/><rect class="t d3" x="615" y="45" width="12" height="12" fill="#56443a"/></g>
    <g class="c"><rect class="t d6" x="629" y="31" width="12" height="12" fill="#413e3a"/><rect class="t d2" x="629" y="45" width="12" height="12" fill="#3f3c3a"/><rect class="t d5" x="644" y="45" width="12" height="12" fill="#726e64" opacity="0.58"/></g>
    <g class="c"><rect class="t d0" x="542" y="60" width="12" height="12" fill="#43413e"/><rect class="t d4" x="557" y="60" width="12" height="12" fill="#6f5549"/><rect class="t d1" x="571" y="60" width="12" height="12" fill="#daab89"/><rect class="t d6" x="542" y="74" width="12" height="12" fill="#4b443f"/><rect class="t d7" x="557" y="74" width="12" height="12" fill="#ac8d72"/><rect class="t d7" x="571" y="74" width="12" height="12" fill="#aa8f79"/><rect class="t d2" x="542" y="89" width="12" height="12" fill="#645b50" opacity="0.85"/><rect class="t d5" x="557" y="89" width="12" height="12" fill="#c7a585"/><rect class="t d3" x="571" y="89" width="12" height="12" fill="#b29079"/></g>
    <g class="c"><rect class="t d0" x="586" y="60" width="12" height="12" fill="#ebbc99"/><rect class="t d4" x="600" y="60" width="12" height="12" fill="#e1b08b"/><rect class="t d1" x="615" y="60" width="12" height="12" fill="#b48768"/><rect class="t d6" x="586" y="74" width="12" height="12" fill="#d1aa8b"/><rect class="t d7" x="600" y="74" width="12" height="12" fill="#a98d76"/><rect class="t d7" x="615" y="74" width="12" height="12" fill="#9c896f"/><rect class="t d2" x="586" y="89" width="12" height="12" fill="#e4b99a"/><rect class="t d5" x="600" y="89" width="12" height="12" fill="#c4997c"/><rect class="t d3" x="615" y="89" width="12" height="12" fill="#c49b7b"/></g>
    <g class="c"><rect class="t d0" x="629" y="60" width="12" height="12" fill="#5f4c3f"/><rect class="t d4" x="644" y="60" width="12" height="12" fill="#443f39"/><rect class="t d6" x="629" y="74" width="12" height="12" fill="#8a745e"/><rect class="t d7" x="644" y="74" width="12" height="12" fill="#3a3631"/><rect class="t d2" x="629" y="89" width="12" height="12" fill="#c09b79"/><rect class="t d5" x="644" y="89" width="12" height="12" fill="#3d352e"/></g>
    <g class="c"><rect class="t d0" x="542" y="103" width="12" height="12" fill="#a98b76" opacity="0.70"/><rect class="t d4" x="557" y="103" width="12" height="12" fill="#dfb893"/><rect class="t d1" x="571" y="103" width="12" height="12" fill="#e6b490"/><rect class="t d7" x="557" y="118" width="12" height="12" fill="#b9906f"/><rect class="t d7" x="571" y="118" width="12" height="12" fill="#a2765c"/><rect class="t d5" x="557" y="132" width="12" height="12" fill="#af9980" opacity="0.68"/><rect class="t d3" x="571" y="132" width="12" height="12" fill="#b08567"/></g>
    <g class="c"><rect class="t d0" x="586" y="103" width="12" height="12" fill="#b8876a"/><rect class="t d4" x="600" y="103" width="12" height="12" fill="#ad7b5e"/><rect class="t d1" x="615" y="103" width="12" height="12" fill="#e1ab83"/><rect class="t d6" x="586" y="118" width="12" height="12" fill="#ad7967"/><rect class="t d7" x="600" y="118" width="12" height="12" fill="#a4705e"/><rect class="t d7" x="615" y="118" width="12" height="12" fill="#a27457"/><rect class="t d2" x="586" y="132" width="12" height="12" fill="#b88968"/><rect class="t d5" x="600" y="132" width="12" height="12" fill="#b68566"/><rect class="t d3" x="615" y="132" width="12" height="12" fill="#987154"/></g>
    <g class="c"><rect class="t d0" x="629" y="103" width="12" height="12" fill="#c89972"/><rect class="t d4" x="644" y="103" width="12" height="12" fill="#775544"/><rect class="t d6" x="629" y="118" width="12" height="12" fill="#a37b5c"/><rect class="t d7" x="644" y="118" width="12" height="12" fill="#94816f" opacity="0.69"/><rect class="t d2" x="629" y="132" width="12" height="12" fill="#896f59" opacity="0.86"/></g>
    <g class="c"><rect class="t d1" x="571" y="147" width="12" height="12" fill="#795b47"/><rect class="t d7" x="571" y="161" width="12" height="12" fill="#b17d5c"/><rect class="t d2" x="542" y="176" width="12" height="12" fill="#c68d67" opacity="0.89"/><rect class="t d5" x="557" y="176" width="12" height="12" fill="#c48a62"/><rect class="t d3" x="571" y="176" width="12" height="12" fill="#c68f68"/></g>
    <g class="c"><rect class="t d0" x="586" y="147" width="12" height="12" fill="#795b45"/><rect class="t d4" x="600" y="147" width="12" height="12" fill="#6d4f3a"/><rect class="t d1" x="615" y="147" width="12" height="12" fill="#624736"/><rect class="t d6" x="586" y="161" width="12" height="12" fill="#8d5b40"/><rect class="t d7" x="600" y="161" width="12" height="12" fill="#89573d"/><rect class="t d7" x="615" y="161" width="12" height="12" fill="#9e6849"/><rect class="t d2" x="586" y="176" width="12" height="12" fill="#c2875e"/><rect class="t d5" x="600" y="176" width="12" height="12" fill="#b27650"/><rect class="t d3" x="615" y="176" width="12" height="12" fill="#a5724f"/></g>
    <g class="c"><rect class="t d0" x="629" y="147" width="12" height="12" fill="#ae9680" opacity="0.63"/><rect class="t d6" x="629" y="161" width="12" height="12" fill="#ac8163" opacity="0.86"/><rect class="t d2" x="629" y="176" width="12" height="12" fill="#684835"/><rect class="t d5" x="644" y="176" width="12" height="12" fill="#a97b5e" opacity="0.79"/></g>
    <g class="c"><rect class="t d4" x="513" y="190" width="12" height="12" fill="#d6ad8d" opacity="0.62"/><rect class="t d1" x="528" y="190" width="12" height="12" fill="#cc8f67"/><rect class="t d6" x="499" y="205" width="12" height="12" fill="#cf946b"/><rect class="t d7" x="513" y="205" width="12" height="12" fill="#d0926a"/><rect class="t d7" x="528" y="205" width="12" height="12" fill="#ce9168"/><rect class="t d2" x="499" y="219" width="12" height="12" fill="#c4865f"/><rect class="t d5" x="513" y="219" width="12" height="12" fill="#d2946b"/><rect class="t d3" x="528" y="219" width="12" height="12" fill="#c38660"/></g>
    <g class="c"><rect class="t d0" x="542" y="190" width="12" height="12" fill="#bf7e58"/><rect class="t d4" x="557" y="190" width="12" height="12" fill="#d1966b"/><rect class="t d1" x="571" y="190" width="12" height="12" fill="#815e46"/><rect class="t d6" x="542" y="205" width="12" height="12" fill="#bf7d57"/><rect class="t d7" x="557" y="205" width="12" height="12" fill="#d29167"/><rect class="t d7" x="571" y="205" width="12" height="12" fill="#ba8460"/><rect class="t d2" x="542" y="219" width="12" height="12" fill="#c7845d"/><rect class="t d5" x="557" y="219" width="12" height="12" fill="#db9a6f"/><rect class="t d3" x="571" y="219" width="12" height="12" fill="#dc9d70"/></g>
    <g class="c"><rect class="t d0" x="586" y="190" width="12" height="12" fill="#bc835c"/><rect class="t d4" x="600" y="190" width="12" height="12" fill="#a8714d"/><rect class="t d1" x="615" y="190" width="12" height="12" fill="#403732"/><rect class="t d6" x="586" y="205" width="12" height="12" fill="#a17356"/><rect class="t d7" x="600" y="205" width="12" height="12" fill="#a07253"/><rect class="t d7" x="615" y="205" width="12" height="12" fill="#6f4d38"/><rect class="t d2" x="586" y="219" width="12" height="12" fill="#bf8561"/><rect class="t d5" x="600" y="219" width="12" height="12" fill="#c8926e"/><rect class="t d3" x="615" y="219" width="12" height="12" fill="#b77550"/></g>
    <g class="c"><rect class="t d0" x="629" y="190" width="12" height="12" fill="#936042"/><rect class="t d4" x="644" y="190" width="12" height="12" fill="#a76845"/><rect class="t d1" x="658" y="190" width="12" height="12" fill="#a46545"/><rect class="t d6" x="629" y="205" width="12" height="12" fill="#af6f49"/><rect class="t d7" x="644" y="205" width="12" height="12" fill="#b6724e"/><rect class="t d7" x="658" y="205" width="12" height="12" fill="#af6d49"/><rect class="t d2" x="629" y="219" width="12" height="12" fill="#c07d56"/><rect class="t d5" x="644" y="219" width="12" height="12" fill="#ce8c62"/><rect class="t d3" x="658" y="219" width="12" height="12" fill="#ba7550"/></g>
    <g class="c"><rect class="t d0" x="673" y="190" width="12" height="12" fill="#b67e59" opacity="0.89"/><rect class="t d6" x="673" y="205" width="12" height="12" fill="#c8845c"/><rect class="t d7" x="687" y="205" width="12" height="12" fill="#c6845c"/><rect class="t d7" x="702" y="205" width="12" height="12" fill="#aa6c48"/><rect class="t d2" x="673" y="219" width="12" height="12" fill="#d39266"/><rect class="t d5" x="687" y="219" width="12" height="12" fill="#ba7b54"/><rect class="t d3" x="702" y="219" width="12" height="12" fill="#a96746"/></g>
    <g class="c"><rect class="t d7" x="484" y="205" width="12" height="12" fill="#d8b090" opacity="0.62"/><rect class="t d3" x="484" y="219" width="12" height="12" fill="#c68761"/></g>
    <g class="c"><rect class="t d2" x="716" y="219" width="12" height="12" fill="#a96f4c"/></g>
    <g class="c"><rect class="t d4" x="470" y="234" width="12" height="12" fill="#d8a983" opacity="0.77"/><rect class="t d1" x="484" y="234" width="12" height="12" fill="#c2845e"/><rect class="t d7" x="470" y="248" width="12" height="12" fill="#d79e73"/><rect class="t d7" x="484" y="248" width="12" height="12" fill="#bf8059"/><rect class="t d5" x="470" y="263" width="12" height="12" fill="#d1966c"/><rect class="t d3" x="484" y="263" width="12" height="12" fill="#bc7e57"/></g>
    <g class="c"><rect class="t d0" x="499" y="234" width="12" height="12" fill="#c0825c"/><rect class="t d4" x="513" y="234" width="12" height="12" fill="#bc7e57"/><rect class="t d1" x="528" y="234" width="12" height="12" fill="#c88a63"/><rect class="t d6" x="499" y="248" width="12" height="12" fill="#ab6d4c"/><rect class="t d7" x="513" y="248" width="12" height="12" fill="#af7350"/><rect class="t d7" x="528" y="248" width="12" height="12" fill="#c2845e"/><rect class="t d2" x="499" y="263" width="12" height="12" fill="#ae704e"/><rect class="t d5" x="513" y="263" width="12" height="12" fill="#a46848"/><rect class="t d3" x="528" y="263" width="12" height="12" fill="#b77753"/></g>
    <g class="c"><rect class="t d0" x="542" y="234" width="12" height="12" fill="#d5946a"/><rect class="t d4" x="557" y="234" width="12" height="12" fill="#dd9c70"/><rect class="t d1" x="571" y="234" width="12" height="12" fill="#db9b6f"/><rect class="t d6" x="542" y="248" width="12" height="12" fill="#d5956a"/><rect class="t d7" x="557" y="248" width="12" height="12" fill="#dd9d70"/><rect class="t d7" x="571" y="248" width="12" height="12" fill="#da996c"/><rect class="t d2" x="542" y="263" width="12" height="12" fill="#cd8d63"/><rect class="t d5" x="557" y="263" width="12" height="12" fill="#d7966a"/><rect class="t d3" x="571" y="263" width="12" height="12" fill="#d5956a"/></g>
    <g class="c"><rect class="t d0" x="586" y="234" width="12" height="12" fill="#c78a61"/><rect class="t d4" x="600" y="234" width="12" height="12" fill="#a47251"/><rect class="t d1" x="615" y="234" width="12" height="12" fill="#c07d54"/><rect class="t d6" x="586" y="248" width="12" height="12" fill="#c98a62"/><rect class="t d7" x="600" y="248" width="12" height="12" fill="#956548"/><rect class="t d7" x="615" y="248" width="12" height="12" fill="#c7835b"/><rect class="t d2" x="586" y="263" width="12" height="12" fill="#ca8c62"/><rect class="t d5" x="600" y="263" width="12" height="12" fill="#825840"/><rect class="t d3" x="615" y="263" width="12" height="12" fill="#c9855d"/></g>
    <g class="c"><rect class="t d0" x="629" y="234" width="12" height="12" fill="#d8966b"/><rect class="t d4" x="644" y="234" width="12" height="12" fill="#db9c6f"/><rect class="t d1" x="658" y="234" width="12" height="12" fill="#c17e56"/><rect class="t d6" x="629" y="248" width="12" height="12" fill="#db9a6d"/><rect class="t d7" x="644" y="248" width="12" height="12" fill="#d39265"/><rect class="t d7" x="658" y="248" width="12" height="12" fill="#b7734e"/><rect class="t d2" x="629" y="263" width="12" height="12" fill="#d7956a"/><rect class="t d5" x="644" y="263" width="12" height="12" fill="#c8865c"/><rect class="t d3" x="658" y="263" width="12" height="12" fill="#b7744f"/></g>
    <g class="c"><rect class="t d0" x="673" y="234" width="12" height="12" fill="#de9f70"/><rect class="t d4" x="687" y="234" width="12" height="12" fill="#ab6e49"/><rect class="t d1" x="702" y="234" width="12" height="12" fill="#a56544"/><rect class="t d6" x="673" y="248" width="12" height="12" fill="#d39467"/><rect class="t d7" x="687" y="248" width="12" height="12" fill="#af704b"/><rect class="t d7" x="702" y="248" width="12" height="12" fill="#ad6c46"/><rect class="t d2" x="673" y="263" width="12" height="12" fill="#b87a54"/><rect class="t d5" x="687" y="263" width="12" height="12" fill="#ac6e4b"/><rect class="t d3" x="702" y="263" width="12" height="12" fill="#c28057"/></g>
    <g class="c"><rect class="t d0" x="716" y="234" width="12" height="12" fill="#ab6c46"/><rect class="t d6" x="716" y="248" width="12" height="12" fill="#bd7d54"/><rect class="t d2" x="716" y="263" width="12" height="12" fill="#b2724b"/></g>
    <g class="c"><rect class="t d0" x="455" y="277" width="12" height="12" fill="#dbb28f" opacity="0.67"/><rect class="t d4" x="470" y="277" width="12" height="12" fill="#d0946a"/><rect class="t d1" x="484" y="277" width="12" height="12" fill="#d0926a"/><rect class="t d6" x="455" y="292" width="12" height="12" fill="#dcb18c" opacity="0.70"/><rect class="t d7" x="470" y="292" width="12" height="12" fill="#d89b6f"/><rect class="t d7" x="484" y="292" width="12" height="12" fill="#d6996d"/><rect class="t d2" x="455" y="306" width="12" height="12" fill="#dfae84" opacity="0.83"/><rect class="t d5" x="470" y="306" width="12" height="12" fill="#dca173"/><rect class="t d3" x="484" y="306" width="12" height="12" fill="#c88a61"/></g>
    <g class="c"><rect class="t d0" x="499" y="277" width="12" height="12" fill="#bf7f58"/><rect class="t d4" x="513" y="277" width="12" height="12" fill="#9b5e40"/><rect class="t d1" x="528" y="277" width="12" height="12" fill="#a96a48"/><rect class="t d6" x="499" y="292" width="12" height="12" fill="#c4835c"/><rect class="t d7" x="513" y="292" width="12" height="12" fill="#995d3f"/><rect class="t d7" x="528" y="292" width="12" height="12" fill="#8e5338"/><rect class="t d2" x="499" y="306" width="12" height="12" fill="#c6865d"/><rect class="t d5" x="513" y="306" width="12" height="12" fill="#9b6042"/><rect class="t d3" x="528" y="306" width="12" height="12" fill="#713f2b"/></g>
    <g class="c"><rect class="t d0" x="542" y="277" width="12" height="12" fill="#bb7a53"/><rect class="t d4" x="557" y="277" width="12" height="12" fill="#c8855d"/><rect class="t d1" x="571" y="277" width="12" height="12" fill="#c4845d"/><rect class="t d6" x="542" y="292" width="12" height="12" fill="#a96746"/><rect class="t d7" x="557" y="292" width="12" height="12" fill="#be7c55"/><rect class="t d7" x="571" y="292" width="12" height="12" fill="#b37450"/><rect class="t d2" x="542" y="306" width="12" height="12" fill="#9b5b3e"/><rect class="t d5" x="557" y="306" width="12" height="12" fill="#b97a55"/><rect class="t d3" x="571" y="306" width="12" height="12" fill="#c98b63"/></g>
    <g class="c"><rect class="t d0" x="586" y="277" width="12" height="12" fill="#c78760"/><rect class="t d4" x="600" y="277" width="12" height="12" fill="#674532"/><rect class="t d1" x="615" y="277" width="12" height="12" fill="#c7845d"/><rect class="t d6" x="586" y="292" width="12" height="12" fill="#b87a54"/><rect class="t d7" x="600" y="292" width="12" height="12" fill="#573d2e"/><rect class="t d7" x="615" y="292" width="12" height="12" fill="#be7c54"/><rect class="t d2" x="586" y="306" width="12" height="12" fill="#c98d64"/><rect class="t d5" x="600" y="306" width="12" height="12" fill="#9d7153"/><rect class="t d3" x="615" y="306" width="12" height="12" fill="#d29367"/></g>
    <g class="c"><rect class="t d0" x="629" y="277" width="12" height="12" fill="#cf8e63"/><rect class="t d4" x="644" y="277" width="12" height="12" fill="#bc7b52"/><rect class="t d1" x="658" y="277" width="12" height="12" fill="#a76645"/><rect class="t d6" x="629" y="292" width="12" height="12" fill="#c28158"/><rect class="t d7" x="644" y="292" width="12" height="12" fill="#9b5e3f"/><rect class="t d7" x="658" y="292" width="12" height="12" fill="#875037"/><rect class="t d2" x="629" y="306" width="12" height="12" fill="#d29368"/><rect class="t d5" x="644" y="306" width="12" height="12" fill="#804c34"/><rect class="t d3" x="658" y="306" width="12" height="12" fill="#ad7352"/></g>
    <g class="c"><rect class="t d0" x="673" y="277" width="12" height="12" fill="#b47450"/><rect class="t d4" x="687" y="277" width="12" height="12" fill="#b27451"/><rect class="t d1" x="702" y="277" width="12" height="12" fill="#c6845b"/><rect class="t d6" x="673" y="292" width="12" height="12" fill="#af714f"/><rect class="t d7" x="687" y="292" width="12" height="12" fill="#c7875e"/><rect class="t d7" x="702" y="292" width="12" height="12" fill="#c38157"/><rect class="t d2" x="673" y="306" width="12" height="12" fill="#cc8d63"/><rect class="t d5" x="687" y="306" width="12" height="12" fill="#c4875e"/><rect class="t d3" x="702" y="306" width="12" height="12" fill="#b77951"/></g>
    <g class="c"><rect class="t d0" x="716" y="277" width="12" height="12" fill="#bc7c53"/><rect class="t d6" x="716" y="292" width="12" height="12" fill="#c07f54"/><rect class="t d2" x="716" y="306" width="12" height="12" fill="#bb7a51"/><rect class="t d5" x="731" y="306" width="12" height="12" fill="#b69271" opacity="0.67"/></g>
    <g class="c"><rect class="t d0" x="455" y="321" width="12" height="12" fill="#d1996e" opacity="0.93"/><rect class="t d4" x="470" y="321" width="12" height="12" fill="#bf825b"/><rect class="t d1" x="484" y="321" width="12" height="12" fill="#a56b4b"/><rect class="t d6" x="455" y="335" width="12" height="12" fill="#bc835b"/><rect class="t d7" x="470" y="335" width="12" height="12" fill="#c98c60"/><rect class="t d7" x="484" y="335" width="12" height="12" fill="#af7651"/><rect class="t d2" x="455" y="350" width="12" height="12" fill="#c68e64" opacity="0.93"/><rect class="t d5" x="470" y="350" width="12" height="12" fill="#c88c62"/><rect class="t d3" x="484" y="350" width="12" height="12" fill="#a06344"/></g>
    <g class="c"><rect class="t d0" x="499" y="321" width="12" height="12" fill="#875138"/><rect class="t d4" x="513" y="321" width="12" height="12" fill="#7d4732"/><rect class="t d1" x="528" y="321" width="12" height="12" fill="#9f6d53"/><rect class="t d6" x="499" y="335" width="12" height="12" fill="#9e6649"/><rect class="t d7" x="513" y="335" width="12" height="12" fill="#b47c59"/><rect class="t d7" x="528" y="335" width="12" height="12" fill="#e4b086"/><rect class="t d2" x="499" y="350" width="12" height="12" fill="#da9c6f"/><rect class="t d5" x="513" y="350" width="12" height="12" fill="#ce8d62"/><rect class="t d3" x="528" y="350" width="12" height="12" fill="#c4845c"/></g>
    <g class="c"><rect class="t d0" x="542" y="321" width="12" height="12" fill="#e4ab7e"/><rect class="t d4" x="557" y="321" width="12" height="12" fill="#e5ac7b"/><rect class="t d1" x="571" y="321" width="12" height="12" fill="#de9f71"/><rect class="t d6" x="542" y="335" width="12" height="12" fill="#cf9165"/><rect class="t d7" x="557" y="335" width="12" height="12" fill="#ce9164"/><rect class="t d7" x="571" y="335" width="12" height="12" fill="#c78358"/><rect class="t d2" x="542" y="350" width="12" height="12" fill="#92583c"/><rect class="t d5" x="557" y="350" width="12" height="12" fill="#8d5436"/><rect class="t d3" x="571" y="350" width="12" height="12" fill="#a56541"/></g>
    <g class="c"><rect class="t d0" x="586" y="321" width="12" height="12" fill="#d9986a"/><rect class="t d4" x="600" y="321" width="12" height="12" fill="#e2a273"/><rect class="t d1" x="615" y="321" width="12" height="12" fill="#e2a374"/><rect class="t d6" x="586" y="335" width="12" height="12" fill="#c98459"/><rect class="t d7" x="600" y="335" width="12" height="12" fill="#c98559"/><rect class="t d7" x="615" y="335" width="12" height="12" fill="#c48057"/><rect class="t d2" x="586" y="350" width="12" height="12" fill="#b7744c"/><rect class="t d5" x="600" y="350" width="12" height="12" fill="#be7d53"/><rect class="t d3" x="615" y="350" width="12" height="12" fill="#be7c52"/></g>
    <g class="c"><rect class="t d0" x="629" y="321" width="12" height="12" fill="#e9ac7d"/><rect class="t d4" x="644" y="321" width="12" height="12" fill="#e0a072"/><rect class="t d1" x="658" y="321" width="12" height="12" fill="#e1a273"/><rect class="t d6" x="629" y="335" width="12" height="12" fill="#bd7c53"/><rect class="t d7" x="644" y="335" width="12" height="12" fill="#c7855b"/><rect class="t d7" x="658" y="335" width="12" height="12" fill="#d09064"/><rect class="t d2" x="629" y="350" width="12" height="12" fill="#be7b52"/><rect class="t d5" x="644" y="350" width="12" height="12" fill="#b06f48"/><rect class="t d3" x="658" y="350" width="12" height="12" fill="#a76642"/></g>
    <g class="c"><rect class="t d0" x="673" y="321" width="12" height="12" fill="#cd8a5e"/><rect class="t d4" x="687" y="321" width="12" height="12" fill="#d29264"/><rect class="t d1" x="702" y="321" width="12" height="12" fill="#ce8e62"/><rect class="t d6" x="673" y="335" width="12" height="12" fill="#cd8b5f"/><rect class="t d7" x="687" y="335" width="12" height="12" fill="#b8754e"/><rect class="t d7" x="702" y="335" width="12" height="12" fill="#a76742"/><rect class="t d2" x="673" y="350" width="12" height="12" fill="#ab6a44"/><rect class="t d5" x="687" y="350" width="12" height="12" fill="#ad6d47"/><rect class="t d3" x="702" y="350" width="12" height="12" fill="#a86743"/></g>
    <g class="c"><rect class="t d0" x="716" y="321" width="12" height="12" fill="#b6774d"/><rect class="t d6" x="716" y="335" width="12" height="12" fill="#ac6f47"/><rect class="t d2" x="716" y="350" width="12" height="12" fill="#ae7953" opacity="0.91"/></g>
    <g class="c"><rect class="t d0" x="455" y="364" width="12" height="12" fill="#c8946c" opacity="0.85"/><rect class="t d4" x="470" y="364" width="12" height="12" fill="#af734d"/><rect class="t d1" x="484" y="364" width="12" height="12" fill="#b47752"/><rect class="t d6" x="455" y="379" width="12" height="12" fill="#c89d79" opacity="0.56"/><rect class="t d7" x="470" y="379" width="12" height="12" fill="#9b623f" opacity="0.80"/><rect class="t d7" x="484" y="379" width="12" height="12" fill="#9d6242" opacity="0.80"/><rect class="t d5" x="470" y="393" width="12" height="12" fill="#a26b46" opacity="0.57"/><rect class="t d3" x="484" y="393" width="12" height="12" fill="#9c623f" opacity="0.57"/></g>
    <g class="c"><rect class="t d0" x="499" y="364" width="12" height="12" fill="#a76b47"/><rect class="t d4" x="513" y="364" width="12" height="12" fill="#965b3c"/><rect class="t d1" x="528" y="364" width="12" height="12" fill="#9f6243"/><rect class="t d6" x="499" y="379" width="12" height="12" fill="#aa6d49" opacity="0.80"/><rect class="t d7" x="513" y="379" width="12" height="12" fill="#b67751" opacity="0.80"/><rect class="t d7" x="528" y="379" width="12" height="12" fill="#a26340" opacity="0.80"/><rect class="t d2" x="499" y="393" width="12" height="12" fill="#935838" opacity="0.57"/><rect class="t d5" x="513" y="393" width="12" height="12" fill="#955939" opacity="0.57"/><rect class="t d3" x="528" y="393" width="12" height="12" fill="#9a5d3c" opacity="0.57"/></g>
    <g class="c"><rect class="t d0" x="542" y="364" width="12" height="12" fill="#bc7c56"/><rect class="t d4" x="557" y="364" width="12" height="12" fill="#b27350"/><rect class="t d1" x="571" y="364" width="12" height="12" fill="#834d33"/><rect class="t d6" x="542" y="379" width="12" height="12" fill="#985c3d" opacity="0.80"/><rect class="t d7" x="557" y="379" width="12" height="12" fill="#9c6041" opacity="0.80"/><rect class="t d7" x="571" y="379" width="12" height="12" fill="#a46543" opacity="0.80"/><rect class="t d2" x="542" y="393" width="12" height="12" fill="#a46542" opacity="0.57"/><rect class="t d5" x="557" y="393" width="12" height="12" fill="#9b5d3a" opacity="0.57"/><rect class="t d3" x="571" y="393" width="12" height="12" fill="#9d5f3c" opacity="0.57"/></g>
    <g class="c"><rect class="t d0" x="586" y="364" width="12" height="12" fill="#925738"/><rect class="t d4" x="600" y="364" width="12" height="12" fill="#9a5d3a"/><rect class="t d1" x="615" y="364" width="12" height="12" fill="#ac6b45"/><rect class="t d6" x="586" y="379" width="12" height="12" fill="#935637" opacity="0.80"/><rect class="t d7" x="600" y="379" width="12" height="12" fill="#8c5234" opacity="0.80"/><rect class="t d7" x="615" y="379" width="12" height="12" fill="#7d482e" opacity="0.80"/><rect class="t d2" x="586" y="393" width="12" height="12" fill="#9c5f3a" opacity="0.57"/><rect class="t d5" x="600" y="393" width="12" height="12" fill="#7b4c2f" opacity="0.57"/><rect class="t d3" x="615" y="393" width="12" height="12" fill="#623c26" opacity="0.57"/></g>
    <g class="c"><rect class="t d0" x="629" y="364" width="12" height="12" fill="#ad6a43"/><rect class="t d4" x="644" y="364" width="12" height="12" fill="#ae6b45"/><rect class="t d1" x="658" y="364" width="12" height="12" fill="#a76541"/><rect class="t d6" x="629" y="379" width="12" height="12" fill="#895032" opacity="0.80"/><rect class="t d7" x="644" y="379" width="12" height="12" fill="#77452b" opacity="0.80"/><rect class="t d7" x="658" y="379" width="12" height="12" fill="#905736" opacity="0.80"/><rect class="t d2" x="629" y="393" width="12" height="12" fill="#6c3d28" opacity="0.57"/><rect class="t d5" x="644" y="393" width="12" height="12" fill="#582e1e" opacity="0.57"/><rect class="t d3" x="658" y="393" width="12" height="12" fill="#5b301f" opacity="0.57"/></g>
    <g class="c"><rect class="t d0" x="673" y="364" width="12" height="12" fill="#9f5f3c"/><rect class="t d4" x="687" y="364" width="12" height="12" fill="#9a5b38"/><rect class="t d1" x="702" y="364" width="12" height="12" fill="#995c39"/><rect class="t d6" x="673" y="379" width="12" height="12" fill="#a56541" opacity="0.80"/><rect class="t d7" x="687" y="379" width="12" height="12" fill="#9c5e3a" opacity="0.80"/><rect class="t d7" x="702" y="379" width="12" height="12" fill="#945837" opacity="0.80"/><rect class="t d2" x="673" y="393" width="12" height="12" fill="#613320" opacity="0.57"/><rect class="t d5" x="687" y="393" width="12" height="12" fill="#774329" opacity="0.57"/><rect class="t d3" x="702" y="393" width="12" height="12" fill="#927154" opacity="0.35"/></g>
    <g class="c"><rect class="t d0" x="716" y="364" width="12" height="12" fill="#b08c6b" opacity="0.58"/></g>
    <g class="c"><rect class="t d1" x="484" y="408" width="12" height="12" fill="#b48f6f" opacity="0.21"/></g>
    <g class="c"><rect class="t d0" x="499" y="408" width="12" height="12" fill="#7c4c31" opacity="0.34"/><rect class="t d4" x="513" y="408" width="12" height="12" fill="#74452b" opacity="0.34"/><rect class="t d1" x="528" y="408" width="12" height="12" fill="#824d30" opacity="0.34"/></g>
    <g class="c"><rect class="t d0" x="542" y="408" width="12" height="12" fill="#7e4b30" opacity="0.34"/><rect class="t d4" x="557" y="408" width="12" height="12" fill="#73432b" opacity="0.34"/><rect class="t d1" x="571" y="408" width="12" height="12" fill="#44352c" opacity="0.34"/></g>
    <g class="c"><rect class="t d0" x="586" y="408" width="12" height="12" fill="#312c28" opacity="0.34"/><rect class="t d4" x="600" y="408" width="12" height="12" fill="#2c2a28" opacity="0.34"/><rect class="t d1" x="615" y="408" width="12" height="12" fill="#43332c" opacity="0.34"/></g>
    <g class="c"><rect class="t d0" x="629" y="408" width="12" height="12" fill="#82492f" opacity="0.34"/><rect class="t d4" x="644" y="408" width="12" height="12" fill="#7a4229" opacity="0.34"/><rect class="t d1" x="658" y="408" width="12" height="12" fill="#774228" opacity="0.34"/></g>
    <g class="c"><rect class="t d0" x="673" y="408" width="12" height="12" fill="#7c452b" opacity="0.34"/><rect class="t d4" x="687" y="408" width="12" height="12" fill="#7c452d" opacity="0.34"/></g>
  </g>

  <!-- Bottom Vignette for Crisp Typography -->
  <rect x="0" y="290" width="1200" height="210" fill="url(#bottom-vignette)" pointer-events="none"/>

  <!-- Tagline (Bottom Left) -->
  <text x="48" y="336" class="font-ui" font-size="14.5" fill="#D4D4D8" letter-spacing="0.01em">
    B.Tech CSE student at SRMCEM building full-stack web apps,
  </text>
  <text x="48" y="357" class="font-ui" font-size="14.5" fill="#D4D4D8" letter-spacing="0.01em">
    AI-assisted tools, and offline-first software.
  </text>

  <!-- Interactive CTA Button (Bottom Right) -->
  <a href="https://ais-pre-p3rnlkaoflt2gydfnhvvbx-9088542849.asia-east1.run.app" target="_blank" rel="noopener noreferrer">
    <g class="btn">
      <rect class="btn-bg" x="960" y="324" width="192" height="42" rx="21"/>
      <rect class="btn-rim" x="962.5" y="326.5" width="187" height="37" rx="18.5"/>
      <rect x="984" y="324" width="144" height="1.5" fill="url(#btn-sheen)" opacity="0.8"/>
      <text x="1047" y="350" text-anchor="middle" class="font-ui" font-size="13" font-weight="600" fill="#FFFFFF">
        Explore the work
      </text>
      <text x="1116" y="350" text-anchor="middle" class="font-ui btn-arrow" font-size="14" font-weight="600" fill="#FFFFFF">
        ↓
      </text>
    </g>
  </a>

  <!-- Display Name Title -->
  <text x="46" y="464" class="font-display hero-name" font-size="94" letter-spacing="-2.8" fill="#F4F4F5">
    Saumy Chaurasia
  </text>
</svg>
<!-- Header Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=auto&height=200&section=header&text=SAUMY%20CHAURASIA%20👋&fontSize=40" alt="Header Banner" />
</p>

<!-- Animated Typing Subtitle -->
<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=F75C7E&center=true&vCenter=true&width=435&lines=Computer+Science+Student;Software+Developer;Passionate+Learner" alt="Typing SVG" />
  </a>
</p>

🎓 **Computer Science Student**, passionate about technology, problem-solving, and building impactful solutions.

---

### 🚀 About Me
- 💻 Strong foundation in **Software Development, Algorithms & Programming**
- 🌐 Exploring **Web Development & Mobile Application Development**
- 🤖 Interested in **Artificial Intelligence & Machine Learning**
- ☁️ Exploring **Cloud Computing**
- 🧠 Passionate about **Problem-Solving & Continuous Learning**
- 🚀 Focused on turning **ideas into practical, impactful technology**
- 🤝 Open to **collaborating on innovative projects**

---

### 🎯 My Goal
To continuously expand my technical skills, build meaningful projects, and contribute to technology that creates a real-world impact.

---

### 🌐 Socials
<p align="left">
  <a href="https://github.com/saumy-chaurasia" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://linkedin.com/in/YOUR-LINKEDIN-USERNAME" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>

---

### 💻 Tech Stack
<p align="left">
  <img src="https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E" alt="JavaScript" />
  <img src="https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB" alt="React" />
  <img src="https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white" alt="NodeJS" />
  <img src="
