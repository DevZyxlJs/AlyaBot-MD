# 🫧 AlyaBot-MD 

**Bot de WhatsApp multifuncional, gratuito y de código abierto, construido sobre [Baileys](https://github.com/WhiskeySockets/Baileys).**

![Node](https://img.shields.io/badge/Node.js-%3E%3D%2018-339933?style=flat-square&logo=node.js&logoColor=white)
![Baileys](https://img.shields.io/badge/Baileys-oficial-7b2cbf?style=flat-square)
![Platform](https://img.shields.io/badge/Plataforma-Cloud%20%7C%20Termux-1c007b?style=flat-square)
![License](https://img.shields.io/badge/Licencia-Open%20Source-9b33b0?style=flat-square)

## 📦 Requisitos

| Requisito | Versión recomendada |
|-----------|---------------------|
| Node.js   | 18 o superior       |
| npm / yarn | Última estable     |
| FFmpeg    | Para multimedia     |
| ImageMagick | Para imágenes     |

> ⚠️ **Importante:** usa siempre la librería **oficial** de Baileys. No instales forks, mods ni variantes no oficiales.

---

## 🚀 Instalación

### ☁️ Cloud (Shell)

```bash
git clone https://github.com/DevZyxlJs/AlyaBot-MD
cd AlyaBot-MD
yarn install   # o: npm install
npm start
```

### 📱 Termux (Android)

**1. Preparar Termux**

```bash
termux-setup-storage
apt update && apt upgrade -y
pkg install -y git nodejs ffmpeg imagemagick yarn
```

**2. Clonar e instalar**

```bash
git clone https://github.com/DevZyxlJs/AlyaBot-MD
cd AlyaBot-MD
yarn install   # o: npm install
npm start
```

> 💡 Si aparece `(Y/I/N/O/D/Z) [default=N] ?`, escribe **`y`** y presiona **Enter**.

---

## 🔁 Mantener el bot activo 24/7 (Termux + PM2)

### Iniciar en segundo plano

```bash
cd AlyaBot-MD
termux-wake-lock
npm i -g pm2
pm2 start index.js --name alyabot
pm2 save
```

### Comandos útiles

| Acción | Comando |
|--------|---------|
| Ver logs en vivo | `pm2 logs alyabot` |
| Ver estado | `pm2 status` |
| Detener | `pm2 stop alyabot` |
| Iniciar de nuevo | `pm2 start alyabot` |
| Reiniciar | `pm2 restart alyabot` |
| Eliminar del historial | `pm2 delete alyabot` |

---

## 🛠️ Solución de problemas

**El bot se quedó en blanco o se cortó el internet**

```bash
cd ~/AlyaBot-MD && npm start
```

**Quiero generar un nuevo inicio de sesión (QR / código)**

Detén el bot (`Ctrl + C`), borra la sesión y vuelve a iniciar:

```bash
cd ~/AlyaBot-MD && rm -rf Sessions/Owner && npm start
```

---

## 🤝 Patrocinadores

### 🪼 Stellar · API
[![Stellar](https://api.stellarwa.xyz/favicon.ico)](https://api.stellarwa.xyz)

| Servicio | Enlace |
|----------|--------|
| Dashboard | [api.stellarwa.xyz](https://api.stellarwa.xyz) |
| Tienda | [Abrir](https://api.stellarwa.xyz/store) |
| Tickets | [Visitar](https://api.stellarwa.xyz/ticket) |
| Changelog | [Visitar](https://api.stellarwa.xyz/changelog) |
| Estado de servicios | [Ver](https://api.stellarwa.xyz/stats) |
| Canal | [Unirse](https://stellarwa.xyz/channel/api) |

### 🪼 Cafirexos · Hosting
[![Cafirexos](https://cdn.cafirexos.com/logos/logo_cfros_2000x2000.png)](https://cafirexos.com)

| Servicio | Enlace |
|----------|--------|
| Sitio web | [Visitar](https://cafirexos.com) |
| Área de clientes | [Abrir](https://cafirexos.com/clientarea.php) |
| Panel | [Abrir](https://panel.cafirexos.com) |
| Estado de servicios | [Ver](https://estado.cafirexos.com) |
| Canal de WhatsApp | [Unirse](https://links.cafirexos.com/whatsapp/canal) |
| Soporte | [Contactar](https://cafirexos.com/contactenos) |

---

## 🌟 Comunidad

- 📢 **Canal oficial:** [stellarwa.xyz/channel](https://stellarwa.xyz/channel)
- 🎉 **Próximamente:** actualización de Año Nuevo con mejoras y correcciones.

---

## 👑 Autor

[![ZyxlJs](https://github.com/DevZyxlJs.png?size=120)](https://stellarwa.xyz)

### 🫶 Colaboradores

<a href="https://stellarwa.xyz/about">
  <img src="https://contrib.rocks/image?repo=DevZyxlJs/AlyaBot-MD" />
</a>

---

<p align="center">
  <sub>Built With 🤍 Stellar (Wxs's) · 2027</sub>
</p>