<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from "vue";
import L from "leaflet";
import "leaflet-routing-machine";

const mapEl = ref(null);
let map = null;
let routingControl = null;

const pointsCount = ref(0);
const distanceText = ref("Distância: —");
const canClear = computed(() => pointsCount.value > 0);

function formatKm(meters) {
  return `${(meters / 1000).toFixed(2)} km`;
}

function getLatLngWaypoints() {
  if (!routingControl) return [];
  return routingControl
    .getWaypoints()
    .map((w) => w.latLng)
    .filter(Boolean);
}

function syncUi() {
  const pts = getLatLngWaypoints();
  pointsCount.value = pts.length;
  if (pts.length < 2) distanceText.value = "Distância: —";
}

function clearRoute() {
  if (!routingControl) return;
  routingControl.setWaypoints([]);
  syncUi();
}

onMounted(() => {
  map = L.map(mapEl.value).setView([-3.7233, -38.520856], 13); // Fortaleza

  // Tema: CARTO Dark Matter (escuro)
  L.tileLayer("https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png", {
    subdomains: "abcd",
    maxZoom: 20,
    attribution: "&copy; OpenStreetMap contributors &copy; CARTO",
  }).addTo(map);

  routingControl = L.Routing.control({
    waypoints: [],
    routeWhileDragging: true,
    addWaypoints: false,
    showAlternatives: false,
    fitSelectedRoutes: true,
    collapsible: true,
    show: false,
    lineOptions: {
      styles: [{ color: "#000080", opacity: 0.95, weight: 6 }],
    },
    router: L.Routing.osrmv1({
      serviceUrl: "https://router.project-osrm.org/route/v1",
    }),
  })
    .on("routesfound", (e) => {
      const route = e.routes?.[0];
      if (!route) return;
      distanceText.value = `Distância: ${formatKm(route.summary.totalDistance)}`;
    })
    .on("routingerror", () => {
      distanceText.value = "Distância: —";
    })
    .on("waypointschanged", () => {
      syncUi();
    })
    .addTo(map);

  map.on("click", (ev) => {
    const pts = getLatLngWaypoints();
    pts.push(ev.latlng);
    routingControl.setWaypoints(pts);
    syncUi();
  });

  syncUi();
});

onBeforeUnmount(() => {
  if (map) {
    map.off();
  }
  if (routingControl) {
    routingControl.off();
    routingControl.remove();
    routingControl = null;
  }
  if (map) {
    map.remove();
    map = null;
  }
});
</script>

<template>
  <div id="hud">
    <h1>Definir rota manualmente</h1>
    <div class="row">
      <span class="badge">Pontos: {{ pointsCount }}</span>
      <span class="badge">{{ distanceText }}</span>
      <button class="btn" :disabled="!canClear" @click="clearRoute">
        Limpar
      </button>
    </div>
    <div class="help">
      Clique no mapa para adicionar pontos (largada, chegada e intermediários).
      Depois arraste os marcadores para ajustar.
    </div>
  </div>

  <div ref="mapEl" id="map"></div>
</template>

<style>
html,
body,
#app {
  height: 100%;
  margin: 0;
}

#map {
  width: 100%;
  height: 100%;
}

#hud {
  position: absolute;
  z-index: 1000;
  top: 12px;
  left: 12px;
  right: 12px;
  max-width: 520px;
  background: rgba(0, 0, 0, 0.55);
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 10px;
  padding: 10px 12px;
  color: #fff;
  font-family:
    system-ui,
    -apple-system,
    Segoe UI,
    Roboto,
    Arial,
    sans-serif;
  backdrop-filter: blur(6px);
}

#hud h1 {
  margin: 0 0 6px;
  font-size: 13px;
  font-weight: 650;
}

#hud .row {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  align-items: center;
  font-size: 12px;
  opacity: 0.95;
}

#hud .badge {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0.18);
  background: rgba(255, 255, 255, 0.06);
  font-variant-numeric: tabular-nums;
}

#hud .btn {
  appearance: none;
  border: 1px solid rgba(255, 255, 255, 0.2);
  background: rgba(255, 255, 255, 0.08);
  color: #fff;
  border-radius: 10px;
  padding: 6px 10px;
  font-size: 12px;
  cursor: pointer;
}

#hud .btn:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}

#hud .help {
  margin-top: 6px;
  font-size: 12px;
  opacity: 0.9;
  line-height: 1.25;
}
</style>
