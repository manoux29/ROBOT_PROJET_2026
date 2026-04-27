# 🤖 Guide Complet : Robot Mobile ROS2 avec STM32 et Raspberry Pi

Ce fichier (`README_2.md`) sert de guide exhaustif, étape par étape, pour configurer, lancer et utiliser le robot mobile de A à Z. Il est basé sur l'architecture complète du projet décrite dans les cours et inclut la configuration du PC Host, du Raspberry Pi, et de la carte STM32.

---

## 🏗️ Architecture Globale du Système

Le système est découpé en trois grands composants :
1. **STM32 (Nucleo F411)** : Exécute un RTOS (FreeRTOS) et Micro-ROS. Gère la boucle fermée de l'asservissement des moteurs, la lecture des capteurs (VL53L0X, Infrarouges, Encodeurs), et l'affichage LCD.
2. **Raspberry Pi (RPI)** : Agit comme un pont intermédiaire. Gère l'acquisition de la caméra, le traitement d'images (OpenCV/ROS2), et fait tourner l'agent Micro-ROS pour faire le lien avec la STM32.
3. **PC Host** : Fait tourner l'Interface Homme Machine (IHM) développée en Python (PyQt5) ainsi qu'une interface Web en React. Le PC contrôle le robot et visualise le flux vidéo.

---

## 🛠️ Étape 1 : Préparation de la STM32 (Micro-ROS et Asservissement)

La carte STM32 doit être flashée avec le code embarqué qui utilise FreeRTOS et Micro-ROS.

### 1.1 Prérequis
- Avoir installé **STM32CubeIDE**.
- Le projet se trouve dans le dossier `WORKSPACE_F411_uROS/base_robot`.

### 1.2 Compilation et Flashage
1. Ouvrez **STM32CubeIDE**.
2. Importez le projet `base_robot` depuis le dossier `WORKSPACE_F411_uROS`.
3. Assurez-vous que l'intégration **Micro-ROS** est correcte (les librairies `libmicroros.a` sont générées ou présentes).
4. Connectez la STM32 Nucleo à votre ordinateur via USB.
5. Compilez le projet (Bouton *Build* ou 🔨).
6. Flashez la carte (Bouton *Run* ou *Debug* 🐛).

### 1.3 Vérification
- Vous pouvez ouvrir un terminal série (ex: PuTTY, minicom) sur le port COM de la STM32 (baudrate : 115200).
- Vous devriez voir le message : `=== Robot STM32 avec micro-ROS ===` s'afficher.

---

## 📡 Étape 2 : Configuration du Raspberry Pi (RPI)

Le Raspberry Pi doit être connecté à la STM32 via USB (UART) et au même réseau WiFi que le PC Host.

### 2.1 Lancement de l'Agent Micro-ROS
Le Raspberry Pi doit faire tourner l'agent Micro-ROS pour relayer les topics de la STM32 sur le réseau ROS2.
Dans un terminal sur le Raspberry Pi :
```bash
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0
```
*(Remplacez `/dev/ttyACM0` par le port série correspondant à la STM32 si nécessaire).*

### 2.2 Lancement de la Caméra et du Traitement d'Image
Le RPI est responsable d'envoyer le flux vidéo. Le code source se trouve dans `IHM_CAMERA/send_camera.cpp`.
Vous devez le compiler via un workspace ROS2 classique (`colcon build`) sur le RPI.
Une fois compilé, lancez le nœud de la caméra :
```bash
ros2 run camera_tracking_node camera_tracking_node
```

---

## 💻 Étape 3 : Configuration du PC Host (IHM et Site Web)

Le PC doit être sur le même réseau WiFi que le RPI pour pouvoir communiquer via ROS2.

### 3.1 Interface Homme-Machine (IHM PyQt5)
L'IHM permet de visualiser les capteurs, de changer le mode, et d'envoyer des commandes de mouvements.
1. Ouvrez un terminal dans le dossier racine du projet.
2. Allez dans le répertoire IHM :
   ```bash
   cd IHM_CAMERA
   ```
3. Assurez-vous d'avoir l'environnement ROS2 sourcé (`source /opt/ros/humble/setup.bash`).
4. Lancez l'application Python :
   ```bash
   python3 py_ihm.py
   ```

### 3.2 Interface Web React (Optionnel / Additionnel)
Si vous souhaitez accéder au site web de monitoring du robot :
1. Dans le dossier racine du projet, lancez :
   ```bash
   npm install --legacy-peer-deps
   npm run build
   npm start &
   ```
2. Le site web s'ouvrira sur `http://localhost:3000`.

---

## 🚀 Lancement Complet de A à Z (Résumé Opérationnel)

Voici la séquence à respecter pour lancer le robot afin que tout fonctionne de manière fluide :

1. **Allumage du matériel** : Allumez l'alimentation des moteurs et du Raspberry Pi. Connectez la STM32 au RPI via USB.
2. **Micro-ROS Agent (RPI)** : Connectez-vous au RPI en SSH et lancez l'agent Micro-ROS.
3. **Nœud Caméra (RPI)** : Dans un second terminal SSH sur le RPI, lancez le nœud de traitement et d'envoi vidéo de la caméra.
4. **Initialisation IHM (PC Host)** : Sur le PC, lancez `py_ihm.py`. Vérifiez que l'interface reçoit bien le flux vidéo et les données capteurs (Topic `/diagnostic/sensor_data`).
5. **Opération du Robot** :
   - Par défaut, le robot démarre ou attend vos commandes.
   - **Mode Manuel** : Utilisez l'IHM pour commander manuellement le robot (Avancer, Reculer, Gauche, Droite, Stop). Le capteur arrière et infrarouge avant protégeront le robot des collisions.
   - **Mode Aléatoire** : Cliquez sur le mode "Aléatoire". Le robot va explorer son environnement de manière autonome et utiliser ses capteurs pour éviter les obstacles.
   - **Mode Caméra (Suivi)** : Cliquez sur le mode "Caméra". Le robot utilisera les données de `send_camera.cpp` (les coordonnées `x, y` de la cible, ex: un objet bleu) pour s'orienter et suivre la cible.

---

## 🛡️ Sécurité et Dépannage
- **Arrêt d'urgence** : En cas de perte de connexion ou d'obstacle critique, le robot repasse en mode d'arrêt d'urgence.
- **Port USB STM32 non reconnu sur le RPI** : Vérifiez les droits (`sudo chmod 666 /dev/ttyACM0`) ou vérifiez que le câble gère les données.
- **Topics ROS2 invisibles** : Vérifiez que le `ROS_DOMAIN_ID` est le même entre le RPI et le PC Host (par défaut dans le code de la STM32 : `11`). Exportez-le avec :
  ```bash
  export ROS_DOMAIN_ID=11
  ```
