# Pre-requisites:

1) VS code
2) Expo go - in mobile phone
3) Node.js
4) Open powershell => `Set ExecutionPolicy --Unrestricted`

# Steps:

1) Create an empty folder-> Native

2) Open VS code => Open folder

3) Open new Terminal

4)Command
  `npx create-expo-app MyApp --template blank`  => Creates a react native app with blank template

5) `cd MyApp`

6)`npx expo install react-dom react-native-web @expo/metro-runtime`

7)`npm run web` => QR code will be created.

8) Scan the QR code in the "EXPO GO" app in mobile phone.

File structure:
.expo => to run the app in mobile
assets/ => img, fonts vdos will be stored


9) Commands to run the app:

## QR will be common, Scanned and run in both Android & ios

`npm start` => Can run on both android and ios

`npm run web` => Bundles web based packages, can run on web

`npm run Android` =>Bundles android related packages

`npm run ios ` =>Bundles ios related packages


10)Create a folder Components
-> Inside that create a file `text.js`

`App.js`
import React from "react";
import Disp from "./Component/text";

export default function App(){
  return(
    <view>
<Disp />
<Disp />
    </view>
  )
}

export default function App(){
  return(
    <view>
<Disp />
<Disp />
    </view>
  )
}`

`text.js`

`// App.js

import React from 'react';

import { View, Text, StyleSheet } from 'react-native';


export default function Disp() {
  return (
    <View style={styles.container}>
      <Text style={styles.text}>Hello, this is printed text!</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center', // center vertically
    alignItems: 'center',     // center horizontally
    backgroundColor: '#f0f0f0',
  },
  text: {
    fontSize: 24,
    color: '#333',
  },
});`
