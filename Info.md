# Questions:
1. Hvilken teknologi bygger systemet på?
2. Hvordan implementeres det i DOMén?
3. Er der et API eller Library der kan hjælpe impementation?
4. Hvilke muligheder er der for implementation?
5. Hvilke hosting muligheder er der i forbindelse med systemet?

## Rive
###  Hvilken teknologi bygger systemet på?
Rive er en real-time animation engine baseret på state machines, vector graphics og runtime rendering. Animationerne eksporteres som .riv filer.

### Hvordan implementeres det i DOMén?
Via <canvas> rendering eller framework-komponenter til React, Vue, Angular og JavaScript.

### Er der et API eller Library der kan hjælpe impementation?
Ja. Rive Runtime API findes til JavaScript, React, React Native, Flutter, iOS, Android og Web. State Machines kan styres programmatisk.

### Hvilke muligheder er der for implementation?
Interaktive UI-animationer, onboarding, micro-interactions, spil-lignende animationer, knapper og komplekse state-baserede animationer.

### Hvilke hosting muligheder er der i forbindelse med systemet?
.riv filer kan hostes på Azure Blob Storage, AWS S3, Vercel, Netlify, CDN eller egen server.


## Spline:
###  Hvilken teknologi bygger systemet på?
Spline er et browserbaseret 3D-designværktøj, der bygger på WebGL og Three.js-lignende rendering til interaktive 3D-scener.

### Hvordan implementeres det i DOMén?
Indlejres typisk via <iframe>, Web Component eller React-komponent, som renderer en WebGL-scene.

### Er der et API eller Library der kan hjælpe impementation?
Ja. Spline Runtime API giver adgang til objekter, events og interaktioner fra JavaScript og React.

### Hvilke muligheder er der for implementation?
Interaktive 3D-produkter, landing pages, produktvisualiseringer, configurators og immersive oplevelser.

### Hvilke hosting muligheder er der i forbindelse med systemet?
Scener kan hostes på Splines egen cloud-platform eller eksporteres og hostes på eget webhotel/CDN.


## Lottiefiles:
### Hvilken teknologi bygger systemet på?
Lottie bygger på Adobe After Effects-animationer eksporteret via Bodymovin som JSON-filer. Afspilles via Lottie runtime.

### Hvordan implementeres det i DOMén?
Renderer som SVG, Canvas eller HTML afhængigt af biblioteket. Indsættes som et DOM-element eller komponent.

### Er der et API eller Library der kan hjælpe impementation?
Ja. Lottie Web (lottie-web), React Lottie, React Native Lottie, Flutter Lottie m.fl.

### Hvilke muligheder er der for implementation?
Loading animations, ikoner, onboarding, marketing-animationer og letvægts-animationer på tværs af platforme.

### Hvilke hosting muligheder er der i forbindelse med systemet?
JSON-filer kan hostes via LottieFiles CDN, Azure, AWS, Vercel, Netlify eller egen server.