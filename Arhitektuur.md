## **Nav**

- [Koduleht 🏠](https://github.com/JekGuz/Linnafooride_juhtimiseks/wiki/Home)
- [Projekti eesmärk 🎯](https://github.com/JekGuz/Linnafooride_juhtimiseks/wiki/Projekti_eesmärk)
- [Probleemi kirjeldus ⚠️](https://github.com/JekGuz/Linnafooride_juhtimiseks/wiki/Probleemi_kirjeldus)
- [Lahenduse kirjeldus 💡](https://github.com/JekGuz/Linnafooride_juhtimiseks/wiki/Lahenduse_kirjeldus)
- [Arhitektuur 🏗️](https://github.com/JekGuz/Linnafooride_juhtimiseks/wiki/Arhitektuur)
- [Riskianalüüs ⚠️](https://github.com/JekGuz/Linnafooride_juhtimiseks/wiki/Riskianaluus)

# 🏗️ **Arhitektuur**
Süsteem on üles ehitatud **moodulstruktuurina**, mis koosneb mitmest eraldi komponendist:

### 🔹 **Frontend**
- **React.js + TailwindCSS** – kasutajaliides fooride ja liiklusinfo jälgimiseks.
- **Google Maps API integreerimine** – reaalajas liikluse visualiseerimine.

### 🔹 **Backend**
- **Flask (Python) / Node.js (Express)** – API ja taustateenuste haldus.
- **Masinõppe algoritmid** – liiklusvoo analüüs ja ennustamine (Scikit-learn, TensorFlow).

### 🔹 **Andmebaas**
- **PostgreSQL** – liiklusandmete ja süsteemilogide salvestamine.
- **Redis** – kiirete vahemäluoperatsioonide jaoks.

### 🔹 **Reaalajas andmevahetus**
- **MQTT / WebSocket** – kiire ja tõhus kommunikatsioon fooride ja süsteemi vahel.
- **IoT-andurid ja kaamerad** – liiklusinfo kogumine reaalajas.

### 🔹 **Logimine ja monitooring**
- **ELK Stack (Elasticsearch, Logstash, Kibana)** – süsteemi logide kogumine ja analüüs.
- **Prometheus + Grafana** – süsteemi jõudluse jälgimine ja analüüs.

### 🔹 **DevOps ja juurutamine**
- **Docker + Kubernetes** – süsteemi paigaldamine ja orkestreerimine.
- **CI/CD (GitHub Actions, Jenkins)** – automaatne testimine ja juurutamine.

**Kuidas süsteem töötab?**
1. **Andurid ja kaamerad koguvad liiklusandmeid** ja saadavad need süsteemi.
2. **Masinõppe algoritmid analüüsivad andmeid** ja määravad optimaalse fooride juhtimise skeemi.
3. **Juhtimissüsteem kohandab fooride töötsükleid** reaalajas vastavalt liiklusoludele.
4. **Kasutajaliides võimaldab monitoorida liiklusvoogu** ja vajadusel käsitsi reguleerida fooride tööd.

---

See projekt aitab kaasa **tuleviku nutikatele linnadele**, kus liiklusvoog on optimeeritud, saaste on minimaalne ning liiklemine on sujuv ja ohutu! 🚦🚀
