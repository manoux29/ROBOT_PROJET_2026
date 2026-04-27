# 🤖 Projet Complet : Robot STM32 avec micro-ROS, IHM Python/C++ et Site Web React

Ce projet est un système robotique complet et distribué composé d'un robot autonome (basé sur un STM32F411 et micro-ROS), d'une interface de contrôle graphique (PyQt5) avec vision par ordinateur (OpenCV/C++), et d'une interface web (React).

Ce README vous explique **le projet de bout en bout** et vous guide **étape par étape pour lancer le système complet**.

---

## 🏗️ Architecture et Explication du Projet de Bout en Bout

Le projet est divisé en **trois grandes parties** qui communiquent ensemble, principalement via le middleware **ROS2 (Robot Operating System)**.

### 1. Le Robot Embarqué (Dossier `WORKSPACE_F411_uROS/`)
C'est le "cerveau physique" du robot, basé sur une carte STM32 (STM32F411).
- **Rôle :** Il contrôle les moteurs (avec asservissement PI), lit les données des capteurs (capteur laser VL53L0X pour l'arrière, capteurs IR pour l'avant, encodeurs pour la vitesse), gère l'évitement d'obstacles, et affiche le mode courant sur un écran LCD Grove.
- **Communication :** Il utilise **micro-ROS** (FreeRTOS) pour s'intégrer nativement à l'écosystème ROS2. Il s'abonne aux commandes de mouvement (`/command/move`) et de changement de mode (`/command/mode`) et publie ses données capteurs (vitesse, obstacles, diagnostic).

### 2. L'Interface IHM & Vision par Ordinateur (Dossier `IHM_CAMERA/`)
C'est la station de contrôle locale (sur le PC).
- **Le Nœud Caméra (`send_camera.cpp`) :** Un programme en C++ avec OpenCV qui capture le flux de la webcam du PC, effectue du traitement d'image (tracking d'objet basé sur la couleur, ex: Bleu) et publie les coordonnées de la cible (`/camera/src_xy`) ainsi que le flux vidéo annoté (`/camera/image_raw`) sur le réseau ROS2.
- **L'Interface Utilisateur (`py_ihm.py`) :** Une application graphique en Python (PyQt5) qui s'abonne aux topics ROS2 pour afficher en temps réel le flux vidéo, les données du robot (vitesse, obstacles), et permet d'envoyer des commandes de mouvement manuelles ou de changer de mode (Manuel, Aléatoire, Suivi Caméra).

### 3. Le Site Web de Contrôle (Dossier `src/`, `public/` et `package.json`)
C'est une interface web moderne développée en React (avec Tailwind CSS et Lucide-react).
- **Rôle :** Elle offre une alternative web ("Site Web Robot") pour surveiller et interagir avec le robot.

---

## 🚀 Étapes pour Lancer le Projet

Puisque le projet est déjà fonctionnel en termes de code, voici la marche à suivre pour démarrer l'ensemble du système.

### ⚠️ Prérequis

Avant de commencer, assurez-vous d'avoir les éléments suivants installés sur votre machine (idéalement sous Ubuntu 22.04) :
- **ROS2 Humble** (ou distribution compatible) sourcé (`source /opt/ros/humble/setup.bash`).
- **micro-ROS Agent** installé et compilé dans un workspace ROS2.
- **Python 3** avec les bibliothèques PyQt5 (`pip install PyQt5 numpy`).
- **OpenCV** et les dépendances ROS2 pour le C++ (`ros-humble-cv-bridge`, `ros-humble-sensor-msgs`, etc.).
- **Node.js** (v16 ou supérieur) et **npm** pour l'interface web.
- Le robot STM32 doit être branché à votre PC (via USB pour le port série et micro-ROS).

---

### ÉTAPE 1 : Démarrer l'Agent micro-ROS (Pont ROS2 <-> Robot)

L'Agent micro-ROS est indispensable pour permettre à la carte STM32 de communiquer avec le réseau ROS2 du PC.

1. Ouvrez un terminal.
2. Sourcez votre environnement ROS2 :
   ```bash
   source /opt/ros/humble/setup.bash
   # Si votre agent micro-ROS est dans un workspace spécifique :
   # source ~/microros_ws/install/setup.bash
   ```
3. Lancez l'agent micro-ROS sur le port série approprié (souvent `/dev/ttyACM0` ou `/dev/ttyUSB0`) :
   ```bash
   ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0 -v6
   ```
   *Note : Le robot STM32 doit être branché et flashé avec le code de `WORKSPACE_F411_uROS`. Une fois l'agent lancé, vous devriez voir des logs indiquant que le client STM32 s'est connecté.*

---

### ÉTAPE 2 : Lancer le Nœud de Tracking Caméra (C++)

Ce programme gère la webcam, détecte la couleur cible et publie sur ROS2.

1. Ouvrez un nouveau terminal et allez dans le dossier du C++.
   ```bash
   cd IHM_CAMERA
   ```
2. Compilez le nœud C++ (s'il n'est pas déjà compilé via colcon ou g++). Si vous avez un fichier binaire (ex: `send_camera`), exécutez-le. Si vous devez le compiler manuellement avec g++ (en supposant que les librairies OpenCV et ROS2 sont liées, ce qui est généralement géré par `CMakeLists.txt` dans un workspace ROS, mais pour un fichier seul) :
   *(S'il est intégré dans un package ROS2, utilisez : `ros2 run <nom_du_package> send_camera`)*.

   Si c'est un exécutable standalone compilé localement :
   ```bash
   ./send_camera
   ```

---

### ÉTAPE 3 : Lancer l'Interface Graphique (IHM en Python)

C'est l'interface principale pour voir la caméra et contrôler le robot via le PC.

1. Ouvrez un nouveau terminal.
2. Sourcez ROS2 (nécessaire car le script Python utilise `rclpy`).
   ```bash
   source /opt/ros/humble/setup.bash
   ```
3. Allez dans le dossier de l'IHM et lancez le script Python :
   ```bash
   cd IHM_CAMERA
   python3 py_ihm.py
   ```
   *Une fenêtre PyQt5 devrait s'ouvrir avec le retour vidéo, les boutons de contrôle (Avant, Arrière, etc.) et le sélecteur de mode.*

---

### ÉTAPE 4 : Lancer le Site Web React (Interface Web)

Si vous souhaitez utiliser l'interface web en plus ou à la place de l'IHM Python.

1. Ouvrez un nouveau terminal à la racine du projet.
2. Installez les dépendances Node.js (la première fois seulement) :
   ```bash
   npm install
   ```
3. Démarrez le serveur de développement React :
   ```bash
   npm start
   ```
4. Votre navigateur devrait s'ouvrir automatiquement sur `http://localhost:3000` affichant le panneau de contrôle du robot.

---

## 🎯 Résumé des Modes du Robot
Depuis l'IHM ou l'interface web, vous pouvez changer le comportement du robot :
- **Mode Manuel (0) :** Vous contrôlez le robot avec les flèches directionnelles de l'IHM. En cas d'obstacle proche, le robot déclenche un arrêt d'urgence.
- **Mode Aléatoire (1) :** Le robot navigue de manière autonome et évite les obstacles grâce à ses capteurs frontaux (IR) et arrière (Laser).
- **Mode Suivi Caméra (2) :** Le robot utilise les coordonnées `/camera/src_xy` envoyées par le nœud C++ pour s'orienter et suivre la couleur cible détectée par la webcam.

🎉 **Félicitations, votre système robotique distribué est maintenant pleinement opérationnel !**
