### Step 1: Project Setup

First, create a new Expo project using a blank template.

```bash
npx create-expo-app expo-deeplink-tutorial --template blank
cd expo-deeplink-tutorial
```

Next, install the required packages for navigation and deep linking:

```bash
npx expo install @react-navigation/native react-native-screens react-native-safe-area-context @react-navigation/stack expo-linking
```

### Step 2: `app.json` Configuration

Configure the `app.json` file to add the custom scheme for deep linking. This allows your app to respond to URLs that start with `myapp://`.

```json
{
  "expo": {
    "name": "expo-deeplink-tutorial",
    "slug": "expo-deeplink-tutorial",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "light",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    "ios": {
      "supportsTablet": true
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      }
    },
    "web": {
      "favicon": "./assets/favicon.png"
    },
    "scheme": "myapp"
  }
}
```

### Step 3: Navigation + Linking Setup

This is the main part of the deep linking setup. We'll create a `linking` object that defines how deep links are mapped to screens.

**`App.js`**
```javascript
// App.js
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createStackNavigator } from '@react-navigation/stack';
import * as Linking from 'expo-linking';

import HomeScreen from './screens/HomeScreen';
import ProfileScreen from './screens/ProfileScreen';
import SettingsScreen from './screens/SettingsScreen';

const Stack = createStackNavigator();

// Define the deep linking configuration
const linking = {
  prefixes: [Linking.createURL('/')], // This will create a prefix like myapp://
  config: {
    screens: {
      Home: 'home',
      Profile: 'profile',
      Settings: 'settings',
    },
  },
};

export default function App() {
  return (
    <NavigationContainer linking={linking}>
      <Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} />
        <Stack.Screen name="Profile" component={ProfileScreen} />
        <Stack.Screen name="Settings" component={SettingsScreen} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

### Step 4: Full Example Code for Screens

Here is the code for the screens:

**`screens/HomeScreen.js`**
```javascript
// screens/HomeScreen.js
import React from 'react';
import { View, Text, Button, StyleSheet } from 'react-native';

export default function HomeScreen({ navigation }) {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Home Screen</Text>
      <Button
        title="Go to Profile"
        onPress={() => navigation.navigate('Profile')}
      />
      <Button
        title="Go to Settings"
        onPress={() => navigation.navigate('Settings')}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
  },
  title: {
    fontSize: 24,
    marginBottom: 16,
  },
});
```

**`screens/ProfileScreen.js`**
```javascript
// screens/ProfileScreen.js
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function ProfileScreen() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Profile Screen</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
  },
  title: {
    fontSize: 24,
    marginBottom: 16,
  },
});
```

**`screens/SettingsScreen.js`**
```javascript
// screens/SettingsScreen.js
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function SettingsScreen() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Settings Screen</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
  },
  title: {
    fontSize: 24,
    marginBottom: 16,
  },
});
```

### Step 5: Explanation of the Deep Linking Flow

1.  **Scheme Registration**: The `scheme` in `app.json` tells the operating system that your app can handle URLs starting with `myapp://`.
2.  **URL Handling**: When a URL like `myapp://profile` is opened, the OS launches your app.
3.  **`expo-linking`**: The `expo-linking` library captures the incoming URL.
4.  **`NavigationContainer`**: The `NavigationContainer` receives the URL from `expo-linking` and uses the `linking` configuration to determine which screen to show.
5.  **Screen Mapping**: The `config.screens` object maps the path of the URL (`profile`) to the corresponding screen name (`Profile`).
6.  **Navigation**: React Navigation then navigates to the `ProfileScreen`.

### Step 6: Teaching Notes + Practice Task

**What is Deep Linking?**

Deep linking is a way to open a specific screen in a mobile app using a URL. This is useful for things like push notifications, email links, and web-to-app banners.

**How to Test Deep Links**

You can test deep links using the `npx uri-scheme` command in your terminal.

*   **iOS Simulator**:
    ```bash
    npx uri-scheme open myapp://profile --ios
    ```
*   **Android Emulator**:
    ```bash
    npx uri-scheme open myapp://settings --android
    ```

**Common Mistakes**

*   **Incorrect Scheme**: Make sure the `scheme` in `app.json` matches the prefix in your `linking` configuration.
*   **Missing Configuration**: Ensure that the `linking` prop is passed to the `NavigationContainer`.
*   **Screen Name Mismatch**: The screen names in the `linking` configuration must match the names of the screens in your navigator.

**Practice Task**

Add a new deep link for `myapp://about` that opens an `AboutScreen`.

1.  Create a new `AboutScreen.js` file in the `screens` directory.
2.  Add the `AboutScreen` to the `StackNavigator` in `App.js`.
3.  Update the `linking` configuration to include a mapping for the `about` path to the `About` screen.
4.  Test the new deep link using the `npx uri-scheme` command.