# Pokédex Kanto
Aplicación web para explorar los 151 Pokémon de Kanto y crear un equipo personalizado, con datos de PokéAPI.

## Tecnologías
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) 
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white) 
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=react-router&logoColor=white) 
![React Hook Form](https://img.shields.io/badge/React%20Hook%20Form-%23EC5990.svg?style=for-the-badge&logo=reacthookform&logoColor=white)
![LocalStorage](https://img.shields.io/badge/LocalStorage-000000?style=for-the-badge&logo=googlechrome&logoColor=white)

## APIs consumidas
![PokeAPI](https://img.shields.io/badge/PokeAPI-FFCB05?style=for-the-badge&logo=pokemon&logoColor=2E6DB4)
![MyMemory Translate](https://img.shields.io/badge/MyMemory%20Translate-2B6CB0?style=for-the-badge&logo=googletranslate&logoColor=white)

## Funcionalidades
- Búsqueda por nombre, filtrado por tipo y ordenación alfabética o por número de Pokédex.
- Fichas con imágenes, tipos, estadísticas, altura, peso y hábitat.
- Descripciones en español con traducción al inglés mediante MyMemory.
- Creación de equipo con nivel, objeto, movimientos y notas mediante formularios con validación.
- Consulta y eliminación de integrantes del equipo.
- Equipo y tema claro/oscuro guardados en `localStorage`.
- Animaciones de carga y mensajes de error

## Instalación y ejecución

Requiere Node.js y npm.

```bash
git clone https://github.com/NereaTM/PokeApi-Kanto-Ui.git
cd PokeApi-Kanto-Ui
npm install
npm run dev
```

Abre la dirección que indique Vite en la terminal.

Los datos se consultan en APIs externas y el equipo se guarda en el navegador, sin backend propio.
