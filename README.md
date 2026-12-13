# Sara: a RASA sales-assistant chatbot for a virtual dressing room

> **Originally built in 2021 as part of my final-year project; uploaded from archive.**
> The code is shown as it was in July 2021, with only secrets removed. It has not been modernised.

Sara is a conversational sales assistant for an online clothing store. A shopper who could not find what they wanted in the virtual fitting room chats with Sara, who asks about the item type, sleeve length, sleeve type, collar and colour, then shows matching garments as images and checks whether the suggestions helped.

## Demo

A full conversation with the trained model: the shopper asks for a red blouse with short sleeves and a collar.

![Sara chat demo: greeting, item type, sleeve length, sleeve type, collar, colour, product suggestions and feedback](docs/sara-demo-chat.png)

<sub>Real replies from the trained Sara model (Rasa 2.8.34), test run Dec 2026, shown in a chat-style layout. Product photos by Robert Chan and leila goodman on [Unsplash](https://unsplash.com).</sub>

## My role

This chatbot was one component of a final-year group project, **"Virtual Dressing Room"**, at the Sri Lanka Institute of Information Technology (SLIIT), published at IEEE ICAC 2021:
[doi.org/10.1109/ICAC54203.2021.9671198](https://doi.org/10.1109/ICAC54203.2021.9671198).

What I did:
- Designed the conversation flow for guided product search (greeting, need for help, item type, sleeve, collar, colour, results, feedback).
- Wrote the NLU training data (23 intents) and the domain, with button-based quick replies and image responses.
- Wrote stories and rules for the two main paths (dress and blouse) plus greeting, goodbye and bot-challenge handling.
- Started a custom action (`action_find_cloth`) for entity-based pattern lookup.
- Deployed the bot to Telegram through a webhook (via ngrok) for the demo.

## Stack

- [Rasa Open Source 2.x](https://rasa.com/docs/rasa/2.x/) (NLU + dialogue management, default DIET / TED pipeline)
- Rasa SDK custom action server (Python)
- Telegram channel connector

## Project layout

```
actions/actions.py        custom action (action_find_cloth)
data/nlu.yml              intents and training examples
data/stories.yml          multi-turn conversation paths (dress, blouse)
data/rules.yml            fixed rules (goodbye, bot challenge, welcome)
domain.yml                intents, entities, slots, responses, buttons, images
config.yml                NLU pipeline and policies (Rasa defaults)
endpoints.yml             action server endpoint
credentials.example.yml   template for channel credentials
```

## How to run

Use Python 3.8 or earlier (Rasa 2.8 does not support newer versions).

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt

rasa train                         # trains a model into models/
rasa run actions                   # terminal 1: custom action server on :5055
rasa shell                         # terminal 2: chat in the terminal
```

### Telegram (optional)

1. Create a bot with [@BotFather](https://t.me/BotFather) and copy its token.
2. `cp credentials.example.yml credentials.yml` and fill in the token, bot username and a public HTTPS URL (for example from ngrok).
3. `rasa run --credentials credentials.yml`

## Planned features (yet to be developed)

The paper describes the full chatbot design. This code covers the guided product search; the parts below were planned but are not implemented yet:

- **Suit recommendations**: suggesting a matching item (for example a skirt for a blouse, or trousers for a T-shirt). Response templates exist in `domain.yml`, but no stories use them yet.
- **Add-to-cart follow-up**: encouraging the shopper to look at a matching item after they add something to the cart.
- **Collaborative filtering**: recommending items using user-based and item-based nearest-neighbour filtering on body measurements, skin tone and past purchases.
- **Backend integration**: connecting the bot to the app's database and API, so product suggestions come from the catalogue instead of fixed image links.
