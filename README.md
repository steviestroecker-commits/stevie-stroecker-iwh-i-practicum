# HubSpot Integration I: Foundations Practicum — The Reading Room

For my practicum, I created The Reading Room: a small web app for browsing a book collection and adding titles to it. HubSpot stores each book as a record in the **Books** custom object.

The homepage shows up to 100 books at a time. Select **Add to this table**, enter the title, author, and genre, then select **Add Book**. Once HubSpot saves the record, the app returns to the homepage and fetches the collection again.

## The collection in HubSpot

[View Books in HubSpot](https://app.hubspot.com/contacts/52521143/objects/2-75846399/views/all/list) · Requires access to the developer test account.

| Field | HubSpot property | Example |
| --- | --- | --- |
| Name (book title) | `name` | The Haunting of Hill House |
| Author | `author` | Shirley Jackson |
| Genre | `genre` | Gothic horror |

All three properties use single-line text. Name is the primary display property. Books can also be associated with contacts in HubSpot.

## Run locally

You’ll need Git, Node.js with npm, and a HubSpot private app with read and write access to custom object records in the account that owns the collection.

### 1. Install the app

```sh
git clone https://github.com/steviestroecker-commits/stevie-stroecker-iwh-i-practicum.git
cd stevie-stroecker-iwh-i-practicum
npm install
```

### 2. Connect to HubSpot

Create a file named `.env` in the same folder as `index.js`.

```dotenv
HUBSPOT_ACCESS_TOKEN=your_private_app_access_token
HUBSPOT_OBJECT_TYPE=2-75846399
```

Replace the token placeholder with your private app’s access token. Keep `.env` local. Git ignores it by default.

The object ID above belongs to the linked test account. To use another collection, set `HUBSPOT_OBJECT_TYPE` to its custom object ID and use a token from that same account. The property names must match the table above.

### 3. Start the server

```sh
node index.js
```

Open [The Reading Room](http://localhost:3000) in your browser. Leave the terminal open while the app runs. Press **Control + C** to stop the server.

## How it works

Express handles three routes on Node.js. Axios sends requests to the HubSpot CRM API, and dotenv loads the local configuration. Pug renders the table and form, with responsive styles in `public/css/style.css`.

| Method | Path | Behavior |
| --- | --- | --- |
| GET | `/` | Fetches the first page of books and renders `homepage.pug`. |
| GET | `/update-cobj` | Renders the entry form in `updates.pug`. |
| POST | `/update-cobj` | Creates a book in HubSpot and redirects to `/` on success. |

The Reading Room was built for HubSpot Academy’s *Integrating With HubSpot I: Foundations* practicum.
