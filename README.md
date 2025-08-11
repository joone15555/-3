<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8" />
  <title>خريطة ومسار وصوت</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />

  <link
    rel="stylesheet"
    href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
  />
  <link
    rel="stylesheet"
    href="https://unpkg.com/leaflet-routing-machine@latest/dist/leaflet-routing-machine.css"
  />
  <style>
    #map {
      height: 600px;
      width: 100%;
    }
    #locationsList ul {
      list-style: none;
      padding: 0;
    }
    #locationsList li {
      cursor: pointer;
      padding: 6px;
      border: 1px solid #ddd;
      margin-bottom: 4px;
      border-radius: 4px;
      max-width: 250px;
    }
    #locationsList li:hover {
      background-color: #eee;
    }
  </style>
</head>
<body>

<h3>اختر مكانًا:</h3>
<div id="locationsList">
  <ul>
    <li onclick="goTo('restaurant1')">مطعم الفتح</li>
    <li onclick="goTo('restaurant2')">مطعم الزهراء</li>
  </ul>
</div>

<div id="map"></div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script src="https://unpkg.com/leaflet-routing-machine@latest/dist/leaflet-routing-machine.js"></script>

<script>
  const map = L.map("map").setView([21.4225, 39.8262], 15);

  L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
    attribution:
      '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
  }).addTo(map);

  const locations = {
    restaurant1: {
      name: { "ar-SA": "مطعم الفتح" },
      coords: [21.4235, 39.828],
    },
    restaurant2: {
      name: { "ar-SA": "مطعم الزهراء" },
      coords: [21.421, 39.825],
    },
  };

  let routingControl = null;
  let userCoords = null;

  // جرب نحدد الموقع عند بدء الصفحة
  map.locate({ setView: false, maxZoom: 16 });

  map.on("locationfound", (e) => {
    userCoords = [e.latitude, e.longitude];
    L.marker(userCoords).addTo(map).bindPopup("موقعك الحالي").openPopup();
  });

  map.on("locationerror", () => {
    alert(
      "تعذر تحديد موقعك، سيتم استخدام نقطة ثابتة كبداية."
    );
    userCoords = [21.4225, 39.8262]; // نقطة ثابتة (باب الحرم مثلاً)
  });

  function speak(text) {
    if ("speechSynthesis" in window) {
      const utterance = new SpeechSynthesisUtterance(text);
      utterance.lang = "ar-SA";
      speechSynthesis.speak(utterance);
    } else {
      alert("المتصفح لا يدعم خاصية الصوت.");
    }
  }

  function goTo(id) {
    if (!userCoords) {
      alert("لم يتم تحديد موقعك بعد، الرجاء الانتظار أو السماح بالوصول.");
      return;
    }

    const dest = locations[id].coords;

    if (routingControl) {
      map.removeControl(routingControl);
    }

    routingControl = L.Routing.control({
      waypoints: [L.latLng(userCoords), L.latLng(dest)],
      routeWhileDragging: false,
      language: "ar",
      showAlternatives: false,
    }).addTo(map);

    speak(locations[id].name["ar-SA"]);
  }
</script>

</body>
</html>
