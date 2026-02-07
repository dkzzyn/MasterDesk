<template>
  <svg xmlns="http://www.w3.org/2000/svg" style="position:absolute;width:0;height:0;overflow:hidden">
    <symbol id="icon-shield" viewBox="0 0 24 24">
      <path d="M12 2l8 3v6c0 5-3.5 9-8 11-4.5-2-8-6-8-11V5l8-3z" />
    </symbol>
    <symbol id="icon-bolt" viewBox="0 0 24 24">
      <path d="M13 2L5 14h6l-2 8 8-12h-6l2-8z" />
    </symbol>
    <symbol id="icon-chart" viewBox="0 0 24 24">
      <path d="M3 20h18v2H3z" />
      <rect x="5" y="10" width="3" height="8" />
      <rect x="10" y="6" width="3" height="12" />
      <rect x="15" y="12" width="3" height="6" />
    </symbol>
    <symbol id="icon-inbox" viewBox="0 0 24 24">
      <path d="M3 7l4-4h10l4 4v10a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3V7zM7 7h10" />
      <path d="M3 14h5l2 2h4l2-2h5" />
    </symbol>
    <symbol id="icon-gear-bolt" viewBox="0 0 24 24">
      <path d="M12 8l-3 5h3l-1 5 4-6h-3l1-4z" />
      <circle cx="12" cy="12" r="8" fill="none" stroke="currentColor" stroke-width="2" />
    </symbol>
    <symbol id="icon-agent" viewBox="0 0 24 24">
      <circle cx="12" cy="8" r="4" />
      <path d="M4 20c0-4 4-6 8-6s8 2 8 6" />
    </symbol>
    <symbol id="icon-ai" viewBox="0 0 24 24">
      <path d="M12 2l2 5 5 2-5 2-2 5-2-5-5-2 5-2 2-5z" />
    </symbol>
    <symbol id="icon-omni" viewBox="0 0 24 24">
      <circle cx="8" cy="12" r="5" />
      <circle cx="16" cy="12" r="5" />
    </symbol>
    <symbol id="icon-automation" viewBox="0 0 24 24">
      <rect x="3" y="4" width="6" height="4" />
      <rect x="15" y="16" width="6" height="4" />
      <circle cx="12" cy="12" r="2" />
      <path d="M9 8l3 4 3-4M12 14v2M6 8H3M21 16h-3" />
    </symbol>
    <symbol id="icon-reports" viewBox="0 0 24 24">
      <rect x="3" y="4" width="18" height="16" rx="2" />
      <rect x="6" y="8" width="3" height="8" />
      <rect x="11" y="10" width="3" height="6" />
      <rect x="16" y="6" width="3" height="10" />
    </symbol>
    <symbol id="icon-knowledge" viewBox="0 0 24 24">
      <path d="M4 5h12a4 4 0 0 1 4 4v10H8a4 4 0 0 1-4-4V5z" />
      <path d="M8 5v14" />
    </symbol>
    <symbol id="icon-security" viewBox="0 0 24 24">
      <rect x="6" y="10" width="12" height="10" rx="2" />
      <path d="M8 10V7a4 4 0 0 1 8 0v3" />
    </symbol>
    <symbol id="icon-speed" viewBox="0 0 24 24">
      <path d="M4 16a8 8 0 1 1 16 0" />
      <path d="M12 12l5-3" />
    </symbol>
    <symbol id="icon-scale" viewBox="0 0 24 24">
      <path d="M3 20h18M5 16h4v4H5zM10 12h4v8h-4zM15 8h4v12h-4z" />
    </symbol>
    <symbol id="icon-star" viewBox="0 0 24 24">
      <path d="M12 2l3.09 6.26L22 9.27l-5 4.87L18.18 22 12 18.56 5.82 22 7 14.14l-5-4.87 6.91-1.01L12 2z" />
    </symbol>
    <symbol id="logo-1" viewBox="0 0 120 24">
      <rect x="0" y="6" width="20" height="12" rx="6" />
      <rect x="24" y="6" width="20" height="12" rx="6" />
      <rect x="48" y="6" width="20" height="12" rx="6" />
      <rect x="72" y="6" width="20" height="12" rx="6" />
      <rect x="96" y="6" width="24" height="12" rx="6" />
    </symbol>
    <symbol id="logo-2" viewBox="0 0 120 24">
      <path d="M5 20V4l15 12L35 4v16h10V4l15 12L75 4v16h10" />
    </symbol>
    <symbol id="logo-3" viewBox="0 0 120 24">
      <circle cx="12" cy="12" r="8" />
      <circle cx="52" cy="12" r="8" />
      <circle cx="92" cy="12" r="8" />
    </symbol>
    <symbol id="logo-4" viewBox="0 0 120 24">
      <path d="M0 16c20-16 40 8 60-4s40 8 60-6" />
    </symbol>
    <symbol id="logo-5" viewBox="0 0 120 24">
      <path d="M16 4l16 6v8c0 6-6 10-16 14-10-4-16-8-16-14V10l16-6z" transform="scale(0.8) translate(10,-2)" />
      <rect x="70" y="6" width="36" height="12" rx="6" />
    </symbol>
    <symbol id="logo-6" viewBox="0 0 120 24">
      <rect x="0" y="0" width="24" height="10" rx="3" />
      <rect x="0" y="14" width="24" height="10" rx="3" />
      <rect x="30" y="0" width="24" height="10" rx="3" />
      <rect x="30" y="14" width="24" height="10" rx="3" />
      <rect x="60" y="0" width="24" height="10" rx="3" />
      <rect x="60" y="14" width="24" height="10" rx="3" />
      <rect x="90" y="0" width="24" height="10" rx="3" />
      <rect x="90" y="14" width="24" height="10" rx="3" />
    </symbol>
    <symbol id="icon-plan-starter" viewBox="0 0 24 24">
      <circle cx="12" cy="12" r="9" fill="none" stroke="currentColor" stroke-width="2" />
      <path d="M12 6l3 4h-2v6h-2V10H9z" />
    </symbol>
    <symbol id="icon-plan-pro" viewBox="0 0 24 24">
      <path d="M6 4h12v3c0 3-4 5-6 5s-6-2-6-5V4z" />
      <path d="M6 4c0 3 2 5 6 5s6-2 6-5" fill="none" stroke="currentColor" stroke-width="2" />
      <path d="M10 12h4v6h-4z" />
    </symbol>
    <symbol id="icon-plan-enterprise" viewBox="0 0 24 24">
      <rect x="5" y="4" width="6" height="16" />
      <rect x="13" y="7" width="6" height="13" />
      <rect x="7" y="6" width="2" height="2" />
      <rect x="7" y="10" width="2" height="2" />
      <rect x="7" y="14" width="2" height="2" />
      <rect x="15" y="9" width="2" height="2" />
      <rect x="15" y="13" width="2" height="2" />
      <rect x="15" y="17" width="2" height="2" />
    </symbol>
  </svg>
</template>
