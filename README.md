# Eduarm Main

## Prérequis

- Ros2 Jazy (scirpt à venir pour l'installer)
- Colcon
- Git et Python 3.9 ou plus récent


## Cloner et installer

```bash
git clone --recursive https://github.com/EduArmProject/eduarm_main.git
```

## Compilation

```bash
colcon build --packages-select <NOM_DU_PACKAGE> --symlink-install
```

- Exemple : compilation du du package eduarm_description 
```bash
colcon build --packages-select eduarm_description --symlink-install
```
> [!WARNING]
> Ne pas oublier de sourcer le fichier `install/setup.bash`

## Packages

### Eduarm_description

- Implementation d'un fichier URDF qui est un prototype 
```bash
ros2 launch eduarm_description description.launch.py
```