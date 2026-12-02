<svg xmlns="http://www.w3.org/2000/svg" width="512" height="512" viewBox="0 0 128 128"
     shape-rendering="crispEdges" image-rendering="pixelated">

  <!-- ===== SKY / BACKGROUND ===== -->
  <rect width="128" height="128" fill="#1a1a2e"/>
  <!-- distant skyline -->
  <rect x="0"  y="40" width="18" height="40" fill="#24243e"/>
  <rect x="22" y="30" width="14" height="50" fill="#2a2a4a"/>
  <rect x="90" y="34" width="16" height="46" fill="#24243e"/>
  <rect x="110" y="42" width="18" height="38" fill="#2a2a4a"/>
  <!-- windows -->
  <g fill="#00d8ff" opacity="0.7">
    <rect x="4" y="46" width="3" height="3"/><rect x="10" y="52" width="3" height="3"/>
    <rect x="26" y="38" width="3" height="3"/><rect x="32" y="44" width="3" height="3"/>
    <rect x="94" y="42" width="3" height="3"/><rect x="100" y="50" width="3" height="3"/>
    <rect x="114" y="48" width="3" height="3"/><rect x="120" y="56" width="3" height="3"/>
  </g>

  <!-- ===== SIDEWALK / STREET ===== -->
  <rect x="0" y="92" width="128" height="10" fill="#3a3a5a"/>
  <rect x="0" y="102" width="128" height="26" fill="#2a2a44"/>
  <!-- road dashes scrolling to sell the walk -->
  <g fill="#ff00aa">
    <rect x="0"   y="114" width="10" height="3">
      <animate attributeName="x" from="0" to="-16" dur="1.2s" repeatCount="indefinite"/>
    </rect>
    <rect x="16"  y="114" width="10" height="3">
      <animate attributeName="x" from="16" to="0" dur="1.2s" repeatCount="indefinite"/>
    </rect>
    <rect x="32"  y="114" width="10" height="3">
      <animate attributeName="x" from="32" to="16" dur="1.2s" repeatCount="indefinite"/>
    </rect>
    <rect x="48"  y="114" width="10" height="3">
      <animate attributeName="x" from="48" to="32" dur="1.2s" repeatCount="indefinite"/>
    </rect>
    <rect x="64"  y="114" width="10" height="3">
      <animate attributeName="x" from="64" to="48" dur="1.2s" repeatCount="indefinite"/>
    </rect>
    <rect x="80"  y="114" width="10" height="3">
      <animate attributeName="x" from="80" to="64" dur="1.2s" repeatCount="indefinite"/>
    </rect>
    <rect x="96"  y="114" width="10" height="3">
      <animate attributeName="x" from="96" to="80" dur="1.2s" repeatCount="indefinite"/>
    </rect>
    <rect x="112" y="114" width="10" height="3">
      <animate attributeName="x" from="112" to="96" dur="1.2s" repeatCount="indefinite"/>
    </rect>
    <rect x="128" y="114" width="10" height="3">
      <animate attributeName="x" from="128" to="112" dur="1.2s" repeatCount="indefinite"/>
    </rect>
  </g>

  <!-- ===== ICE CREAM SHOP (scrolls past) ===== -->
  <g>
    <animateTransform attributeName="transform" type="translate"
      from="0 0" to="-128 0" dur="8s" repeatCount="indefinite"/>
    <!-- shop body -->
    <rect x="86" y="58" width="40" height="34" fill="#ff8fc7"/>
    <rect x="86" y="58" width="40" height="4"  fill="#ff00aa"/>
    <!-- awning stripes -->
    <g>
      <rect x="86" y="62" width="5" height="6" fill="#ffffff"/>
      <rect x="96" y="62" width="5" height="6" fill="#ffffff"/>
      <rect x="106" y="62" width="5" height="6" fill="#ffffff"/>
      <rect x="116" y="62" width="5" height="6" fill="#ffffff"/>
    </g>
    <!-- door -->
    <rect x="100" y="74" width="12" height="18" fill="#5a2a44"/>
    <rect x="109" y="82" width="2" height="2" fill="#00d8ff"/>
    <!-- window -->
    <rect x="88" y="74" width="9" height="10" fill="#43c6ac"/>
    <rect x="88" y="74" width="9" height="2"  fill="#00d8ff"/>
    <!-- big ice cream cone sign -->
    <g>
      <rect x="118" y="70" width="4" height="4" fill="#d9a066"/>   <!-- cone -->
      <rect x="117" y="66" width="6" height="5" fill="#ff00aa"/>   <!-- scoop 1 -->
      <rect x="118" y="62" width="4" height="5" fill="#00d8ff"/>   <!-- scoop 2 -->
      <rect x="119" y="60" width="2" height="3" fill="#ffd93d"/>   <!-- cherry -->
    </g>
    <!-- shop sign -->
    <rect x="90" y="54" width="32" height="4" fill="#8a2be2"/>
  </g>

  <!-- ===== HULK (static position, walking-in-place + head glance) ===== -->
  <g>
    <!-- subtle body bob -->
    <animateTransform attributeName="transform" type="translate"
      values="0 0; 0 -1; 0 0; 0 -1; 0 0" dur="0.6s" repeatCount="indefinite"/>

    <!-- HEAD group: turns to look at shop then back -->
    <g>
      <animateTransform attributeName="transform" type="rotate"
        values="0 30 30; 0 30 30; -8 30 30; -8 30 30; 0 30 30; 0 30 30"
        dur="4s" repeatCount="indefinite"/>
      <!-- neck -->
      <rect x="27" y="52" width="6" height="4" fill="#2e8b3a"/>
      <!-- head -->
      <rect x="24" y="40" width="12" height="13" fill="#3cb043"/>
      <rect x="23" y="43" width="14" height="9"  fill="#3cb043"/>
      <!-- hair -->
      <rect x="24" y="38" width="12" height="4" fill="#1f5c28"/>
      <rect x="23" y="40" width="2"  height="6" fill="#1f5c28"/>
      <rect x="35" y="40" width="2"  height="6" fill="#1f5c28"/>
      <!-- brow -->
      <rect x="25" y="45" width="10" height="2" fill="#2e8b3a"/>
      <!-- eyes -->
      <rect x="26" y="47" width="2" height="2" fill="#eaffea"/>
      <rect x="32" y="47" width="2" height="2" fill="#eaffea"/>
      <rect x="26" y="47" width="1" height="1" fill="#111"/>
      <rect x="33" y="47" width="1" height="1" fill="#111"/>
      <!-- angry mouth -->
      <rect x="27" y="51" width="6" height="1" fill="#1f5c28"/>
      <!-- jaw -->
      <rect x="26" y="52" width="8" height="2" fill="#2e8b3a"/>
    </g>

    <!-- TORSO -->
    <rect x="20" y="56" width="20" height="18" fill="#3cb043"/>
    <!-- pecs / muscle shading -->
    <rect x="24" y="58" width="5" height="3" fill="#4fd657"/>
    <rect x="31" y="58" width="5" height="3" fill="#4fd657"/>
    <rect x="20" y="56" width="3" height="18" fill="#2e8b3a"/>
    <rect x="37" y="56" width="3" height="18" fill="#2e8b3a"/>
    <!-- torn purple pants -->
    <rect x="20" y="72" width="20" height="8" fill="#6a2c9a"/>
    <rect x="20" y="72" width="3"  height="4" fill="#3cb043"/>
    <rect x="37" y="72" width="3"  height="4" fill="#3cb043"/>

    <!-- LEFT ARM + FIST (fist clenches) -->
    <g>
      <rect x="14" y="58" width="6" height="14" fill="#3cb043"/>
      <rect x="14" y="58" width="2" height="14" fill="#2e8b3a"/>
      <!-- fist -->
      <g>
        <animateTransform attributeName="transform" type="scale"
          values="1 1; 1.25 1.25; 1 1" dur="0.8s" repeatCount="indefinite"
          additive="sum"/>
        <rect x="11" y="70" width="9" height="8" fill="#3cb043"/>
        <rect x="11" y="74" width="9" height="1" fill="#2e8b3a"/>
      </g>
    </g>

    <!-- RIGHT ARM + FIST -->
    <g>
      <rect x="40" y="58" width="6" height="14" fill="#3cb043"/>
      <rect x="44" y="58" width="2" height="14" fill="#2e8b3a"/>
      <g>
        <animateTransform attributeName="transform" type="scale"
          values="1 1; 1.25 1.25; 1 1" dur="0.8s" repeatCount="indefinite"
          additive="sum"/>
        <rect x="40" y="70" width="9" height="8" fill="#3cb043"/>
        <rect x="40" y="74" width="9" height="1" fill="#2e8b3a"/>
      </g>
    </g>

    <!-- LEGS (walk cycle) -->
    <g>
      <rect x="22" y="80" width="6" height="12" fill="#6a2c9a">
        <animate attributeName="height" values="12;10;12" dur="0.6s" repeatCount="indefinite"/>
      </rect>
      <rect x="32" y="80" width="6" height="12" fill="#6a2c9a">
        <animate attributeName="height" values="10;12;10" dur="0.6s" repeatCount="indefinite"/>
      </rect>
      <!-- feet -->
      <rect x="20" y="91" width="9" height="3" fill="#1f5c28"/>
      <rect x="31" y="91" width="9" height="3" fill="#1f5c28"/>
    </g>
  </g>

  <!-- ===== "HULK WANTS" pulsing text ===== -->
  <g font-family="monospace" font-weight="bold" font-size="12" text-anchor="middle">
    <text x="64" y="22" fill="#43c6ac">
      HULK WANTS
      <animate attributeName="opacity" values="1;0.25;1" dur="1.6s" repeatCount="indefinite"/>
    </text>
    <text x="64" y="22" fill="#00d8ff" opacity="0.6">
      HULK WANTS
      <animate attributeName="opacity" values="0;0.6;0" dur="1.6s" repeatCount="indefinite"/>
    </text>
  </g>

</svg>
