# Ionic Tutorial 1 : Warming Up
**What are we going to build?**

There's so many Accordion List used by the web and mobile application for simplified looks of their list. Some framework makes Accordion feature as their basic widget but in Ionic 3 you will not find it as a widget. In this case, we will try to make Accordion list by our own way using new tags style of Angular. So, don't waste your time let's started.

## 1. Create New Ionic 3 Project
As usual, we always start a tutorial by creating a new project. Before we started the new project, make sure you have update your Ionic and Cordova to the latest version.

```bash
sudo npm install -g ionic
sudo npm install -g cordova
```

Now, go to your projects or examples folders then start the new blank project by this command.

```bash
ionic start IonicAccordion blank
```

## 2. Create a List of Objects
Open and edit file "**src/pages/home/home.ts**" declare an array variable and fill it with some data. We will use fields title and description. So, our "**home.ts**" will like this.


```javascript
import { Component } from '@angular/core';

import { NavController } from 'ionic-angular';

@Component({
  selector: 'page-home',
  templateUrl: 'home.html'
})
export class HomePage {

  tourismLists = [
    { name: "Pulau Rawa", description: "Did you know there's paradise on earth? Yup! And it's called 'RAWA'. A dream of an island 16km off the coast of Mersing. Stretches of white sugary sand, secluded beaches, clear green water and swaying palm fronds offering cooling shades." },
    { nam: "Lang Tengah Island", description: "Lang Tengah Island is an island off the coast of Terengganu. It features crystal clear seawater, white beaches and an untouched tropical jungle" },
    { name: "Pulau Beras Basah", description: "One of the most known islands of Langkawi Pulau Beras Basah (The Island of Wet Rice) is located at the west end of Langkawi." },
    { name: "Pulau Redang", description: "Redang Island, locally known as Pulau Redang or just \"Redang\" is one of the largest islands off the east coast of Malaysia. It is one of nine islands, which form a marine park, and which offer snorkeling and diving opportunities" },
    { name: "Langkawi Island", description: "Langkawi, officially known as Langkawi, the Jewel of Kedah (Malay: Langkawi Permata Kedah) is an archipelago of 104 islands in the Andaman Sea, some 30 km off the mainland coast of northwestern Malaysia." }
  ];

  constructor(public navCtrl: NavController) {

  }

}
```


