# Editing Platform

  

This repository contains the code for a lightweight browser-based editing platform used in Scientific Writing Assistance.

It uses Firebase + Firepad + CodeMirror to allow real-time collaborative editing of abstracts while also displaying task-specific instructions side-by-side.

The official Firepad is currently unavailable, and we are hosting Firepad through Firebase ourselves. 

For any questions or concerns please contact: lee.11501@osu.edu

  

## Overview

  

We load excerpts and absracts dynamically from a CSV file (`version_contents.csv`), and based on URL parameters it shows:

*  **Left panel**: article excerpt 

*  **Right panel**: Firepad with abstract pre-filled


All editing keystrokes + history are stored in Firebase Realtime Database.

## Repository Structure

| Path | Description |

| `/content/` | 3 examples of excerpts to be displayed (left panel) |

| `/abstract/` | 3 examples of abstract to be displayed through Firepad (right panel) |

| `/version_contents.csv` | mapping of versions → which excerpts and abstracts to load |

| `/index.html` | main platform |

## Contents Setup
Excerpts and abstract pairs will be loaded according to `version_contents.csv`, which controls  which files to load for each version + pad number. In our study, each author is matched with a version. Each version has three different tasks. 

`version_contents.csv` needs to be formattted as example below:

`version,html1,abstract1,html2,abstract2,html3,abstract3 0,content1.html,abstract1.html,content2.html,abstract2.html,content3.html,abstract3.html` 

Meaning:

-   `version=0` has 3 tasks 1, 2, 3
    
-   for example: `?version=0&pad=<<padname>>&num=2` loads:
    
    -   Left = `content2.html`
        
    -   Right = `abstract2.html`

## Firebase Setup
This platform requires your own Firebase project.

Steps:

1. Go to Firebase Console → Create a new project

2. Build → **Realtime Database** → Create Database

3. Realtime Database → **Rules** → Replace rules with `firepad_rules.json`

4. Go to Firebase Setting → Add Web App
5. Name your Web App and select `Use npm` 
6. Copy generated Firebase config and replace the config block in `index.html`:

```js

const  firebaseConfig = {
                apiKey: "YOUR_API_KEY",
                authDomain: "YOUR_DOMAIN",
                databaseURL: "YOUR_DB_URL",
                projectId: "YOUR_PROJECT_ID",
                storageBucket: "YOUR_BUCKET",
                messagingSenderId: "YOUR_SENDER_ID",
                appId: "YOUR_APP_ID",
                measurementId: "YOUR_MEASUREMENT_ID"
            };

```

7. Install Firebase through `npm install firebase` if not already installed.

  

Firepad will automatically save + load edits for each pad/version key.  

Example URL:

  

```

index.html?version=3&pad=<<padname>>&num=2

```

  




  

## Running Locally

  

1. Clone repo:

  

```

git clone <this_repo>

cd <repo>

```

  

2. Serve as static site. We used github web hosting. 

  

3. Open in browser:

  

```

http://<<your-hosting-website>>/index.html?version=1&pad=<<padname>>&num=1

```


## URL Parameter Setup

| `version` | identifies which row in version_contents.csv to load |

| `pad` | firebase reference folder name, can be random |

| `num` | which task (1 / 2 / 3) |


