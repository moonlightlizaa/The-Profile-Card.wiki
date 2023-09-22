# Bouwen

Ik leg hier stap voor stap uit hoe slice machine werkt en hoe het werkt om met slices te werken!

---

### Stap 1

Als eerst maak je een Slice aan in Slice Machine. Hierin kan je verschillende fields toevoegen. Omdat ik een basic template heb gebruikt van Prismic was er al een Slice aangemaakt, met daarin de Content (RichText field) field. Hierin staat er een voorbeeld tekst. 

Om te testen hoe het werkt heb ik een extra text field toegevoegd en heb ik het de naam **bio_tekst** gegeven. Ook heb ik een image field toegevoegd en het de naam **profile_picture** gegeven. 

<img width="1258" alt="Screenshot 2023-09-07 at 10 37 25 PM" src="https://github.com/moonlightlizaa/your-tribe-for-life-profile-card/assets/106411511/4a9d58b1-278b-472f-8ee1-b80ada0f31f2">

---

### Stap 2:

Hierna ben ik naar prismic.io gegaan om de fields te vullen met de content die ik nodig heb op de pagina. Hier kan je afbeeldingen, tekst en nog veel meer toevoegen. 

<img width="1724" alt="Screenshot 2023-09-07 at 10 41 40 PM" src="https://github.com/moonlightlizaa/your-tribe-for-life-profile-card/assets/106411511/a218b406-74ce-4a96-8f74-6cfbf45d9287">

---

### Stap 3:

Nu ik de content heb klaargezet is het tijd om in de code te gaan en de aanpassingen toe te voegen. Als je terug kijkt bij de eerste screenshot zie je dat er code snippets zijn om te helpen hiermee. 

Het gaat er nu om dat je wel in de juiste file de aanpassingen maakt. In `index.svelte` kan je de aanpassingen van de slice toevoegen. Op dit moment staat alleen maar de content field erin die in de basic template van Prismic al aanwezig was. Dat betekend dat ik **profile_picture** en **bio_text** zelf nog in de code moet zetten. Dat gaat makkelijk door de code snippet die je gratis en voor niets van Prismic krijgt erin te plakken.

![codesnippet](https://github.com/moonlightlizaa/your-tribe-for-life-profile-card/assets/106411511/c612524c-578f-4a25-86ef-dc9107548772)


Het belangrijkste (waar ik pas wat later achterkwam) is dat je deze line moet toevoegen zodat je geen error krijgt bij de afbeeldingen. 

```jsx
import { PrismicImage } from '@prismicio/svelte';
```

Nadat ik alle code snippets van Prismic heb toegevoegd ziet de code er zo uit: (Ik heb de afbeelding in een aparte section gezet.)

<img width="1363" alt="Screenshot 2023-09-07 at 10 53 23 PM" src="https://github.com/moonlightlizaa/your-tribe-for-life-profile-card/assets/106411511/0640a91d-e14c-4ceb-9456-6ece0a094e40">


<img width="1792" alt="Screenshot 2023-09-07 at 10 51 53 PM" src="https://github.com/moonlightlizaa/your-tribe-for-life-profile-card/assets/106411511/860cfa21-ad69-47ab-ba23-e21bfd7221ec">

---

Je kan nu ook CSS toevoegen. Dit kan je doen in de `<style>` tag onderaan in de code. Ik heb om het te testen, alles in een grid gezet. 

Hieronder kan je zien hoe ik dat heb gedaan. 

<img width="1374" alt="Screenshot 2023-09-07 at 10 57 11 PM" src="https://github.com/moonlightlizaa/your-tribe-for-life-profile-card/assets/106411511/bde9de31-45dd-43c9-be34-3c4f750596c8">


---

### Het resultaat

<img width="1792" alt="Screenshot 2023-09-07 at 10 57 49 PM" src="https://github.com/moonlightlizaa/your-tribe-for-life-profile-card/assets/106411511/96683a23-4c39-4009-b164-785eeb773f1e">
