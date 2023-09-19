### Prismic

Om te beginnen met bouwen zijn ben ik eerst gaan kijken hoe ik de data konden invoeren in prismic, door de docs te lezen en videos te kijken over pages en custom types weten ik globaal hoe je een pagina maakt met data. 

bronnen:
[Video Sveltekite en prismic](https://www.youtube.com/watch?v=mDQy0NsBrwg&t=2322s&ab_channel=Prismic),
[Slice machine](https://prismic.io/docs/slice-machine)


***

### Fetch

dit is de fetch die ik uit voer om de data op te halen, eerst selecteer ik de type en de uid.

```js 
import { createClient } from "$lib/prismicio";

export async function load({ fetch, request }) {
  const client = createClient({ fetch, request });
  const document = await client.getByUID("profilecard", "home");
  return document.data;
}
```

Er deden zich veel problemen voordat het werkend was, je moest ook in ``prismicio.js`` de juiste route aangeven. Dit duurde even voordat ik hier achter was. het is het werkend op deze manier.

```js
const routes = [
  {
    type: "profilecard",
    path: "/",
  },
  // {
  //   type: "page",
  //   path: "/:uid",
  // },
];
````

Doormiddel van deze code kan ik de data ophalen:

```js
  export let data;
```

En vervolgens kan ik dit gebruiken in de svelte file:

```html 
      <h1>
        {data.slices[0].primary.name[0].text}
        {data.slices[0].primary.lastename[0].text}
      </h1>
```

***

### Nesting css

Ik heb tijdens dit project gebruik gemaakt van css nesting, erg handig vind ik zelf. Ook de eerste keer dat ik hier mee heb gewerkt.

```css
  .personal_info {
    display: flex;
    flex-direction: column;
    justify-content: space-around;
    align-items: center;
    width: 35vw;
    height: 100%;

    & .name p {
      opacity: 0.7;
      text-align: center;
    }

    & .picture img {
      width: 100%;
      border-radius: 50%;
      border: 3px solid var(--textcolor);
    }
  }
```

***


### Responsive 

Het visitekaartje is responsive gemaakt doormiddel van media queries, hier code hoe het is opgebouwd:

```css
  @media (max-width: 1051px) {
      
      .card {
        display: flex;
        flex-direction: column;
      }

      .personal_info {
        display: flex;
        flex-direction: row;
        justify-content: space-around;
        width: 100%;
      }
    }


    @media (max-width: 515px) { 
      .about_me {
        display: flex;
        flex-direction: column;
        width: fit-content;
      }

      .story {
        width: 100%;
        margin-top: 1rem;
      }

      h3, p {
        width: 200px;
      }
    }
```

