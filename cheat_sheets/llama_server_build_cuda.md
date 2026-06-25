# llama-server sur Linux/WSL avec build CMake

Documentation utile :

- llama.cpp build : <https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md>
- CUDA Linux : <https://docs.nvidia.com/cuda/cuda-installation-guide-linux/>
- CUDA on WSL : <https://docs.nvidia.com/cuda/wsl-user-guide/index.html>
- CUDA downloads : <https://developer.nvidia.com/cuda-downloads>
- CUDA GPU compute capability : <https://developer.nvidia.com/cuda-gpus>
- CUDA archive : <https://developer.nvidia.com/cuda-toolkit-archive>

## A quoi ca sert

- Compiler `llama.cpp` soi-meme pour obtenir `llama-server`.
- Choisir un backend CPU ou CUDA selon la machine.
- Garder la main sur la version de `llama.cpp`, CMake et CUDA Toolkit.

## 1. Ce qu'il faut distinguer

- `llama-server` n'est pas un projet separe : c'est un binaire genere par le build de `llama.cpp`.
- Linux natif : on peut installer CUDA Toolkit normalement.
- WSL2 : il faut un driver NVIDIA cote Windows et ne pas installer de driver Linux NVIDIA dans WSL.
- Pour WSL, preferer le package `WSL-Ubuntu` sur le site NVIDIA, ou a defaut installer seulement `cuda-toolkit-X-Y`, jamais `cuda`, `cuda-12-x` ou `cuda-drivers`.

## 2. Prerequis

### Linux Ubuntu/Debian

```bash
sudo apt update
sudo apt install -y git cmake build-essential ninja-build pkg-config curl
```

Optionnel mais utile :

```bash
sudo apt install -y ccache libssl-dev ccache
```

### WSL2 cote Windows

```powershell
wsl --install
wsl --update
```

- Installer le driver NVIDIA Windows recent compatible WSL2.
- Verifier que la distro WSL est bien en version 2.
- Ne pas installer de driver Linux NVIDIA dans WSL.

### Verification GPU

Linux natif :

```bash
lspci | grep -i nvidia
```

WSL :

```bash
/usr/lib/wsl/lib/nvidia-smi
```

Linux natif si `nvidia-smi` est dans le `PATH` :

```bash
nvidia-smi
```

## 3. Choisir la version de llama.cpp

### Derniere version stable du repo

```bash
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
```

### Version precise

Lister les tags :

```bash
git ls-remote --tags https://github.com/ggml-org/llama.cpp
```

Cloner puis se placer sur un tag ou commit :

```bash
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
git checkout b9771
```

Regle simple :

- environnement de formation stable : choisir un tag connu et le garder pour tout le groupe
- machine perso ou labo : `master` peut convenir, mais il bouge souvent

## 4. Choisir la version de CUDA Toolkit

### Ce qu'il faut verifier avant de choisir

- version de la distribution supportee par NVIDIA
- version du compilateur GCC disponible
- compatibilite avec votre GPU et votre driver
- besoin de stabilite versus besoin des dernieres optimisations

### Regle pratique

- prendre une version recente supportee officiellement par votre distribution
- si vous voulez figer l'environnement, installer une branche precise, par exemple `12.8` ou `13.0`
- si plusieurs versions CUDA coexistent, pointer explicitement CMake vers le bon `nvcc`

### Ou telecharger

- derniere version : <https://developer.nvidia.com/cuda-downloads>
- anciennes versions : <https://developer.nvidia.com/cuda-toolkit-archive>

## 5. Installer CUDA Toolkit sur Ubuntu/Debian

### Methode recommandee pour WSL

- Aller sur la page CUDA Downloads.
- Choisir : `Linux` -> votre architecture -> votre distribution -> votre version.
- Choisir de preference l'installation par repository `deb` ou `deb (network)`.

### Cas Ubuntu avec repository NVIDIA

Exemple de logique :

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update
```

Installer la branche precise voulue :

```bash
sudo apt install -y cuda-toolkit-13-0
```

Ou la branche majeure :

```bash
sudo apt install -y cuda-toolkit-13
```

Ou la meta package qui suit la derniere release :

```bash
sudo apt install -y cuda-toolkit
```

### Pourquoi preferer `cuda-toolkit-X-Y`

- version reproductible
- evite les upgrades surprises
- pratique pour une salle de cours ou un serveur partage

### Variables d'environnement si necessaire

Si `nvcc` n'est pas trouve :

```bash
export PATH=/usr/local/cuda-13.0/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda-13.0/lib64:$LD_LIBRARY_PATH
```

Ajout persistant dans `~/.bashrc` ou `~/.zshrc` :

```bash
echo 'export PATH=/usr/local/cuda-13.0/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda-13.0/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc
```

### Verifier l'installation

```bash
nvcc --version
nvidia-smi
```

## 6. Installer CUDA Toolkit dans WSL2

### Regle critique

- le driver GPU reste sur Windows
- dans WSL, installer seulement le toolkit
- ne pas installer un package qui tente d'ajouter le driver Linux

### Methode recommandee

- Aller sur CUDA Downloads.
- Choisir `Linux` -> `x86_64` -> `WSL-Ubuntu`.
- Suivre les commandes proposees par NVIDIA pour cette cible.

### Si vous passez par les paquets Ubuntu classiques dans WSL

Utiliser uniquement une meta package de type :

```bash
sudo apt install -y cuda-toolkit-13-0
```

Ne pas utiliser :

```bash
sudo apt install cuda
sudo apt install cuda-13-0
sudo apt install cuda-drivers
```

### Verification WSL

```bash
/usr/lib/wsl/lib/nvidia-smi
nvcc --version
```

## 7. Compiler llama.cpp avec CMake

### Build CPU minimal

```bash
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build -G Ninja
cmake --build build --config Release -j
```

Le binaire serveur sera typiquement ici :

```bash
./build/bin/llama-server
```

### Build CUDA

```bash
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build -G Ninja -DGGML_CUDA=ON
cmake --build build --config Release -j
```

### Build CUDA non natif

Utile si le build ne doit pas dependre de la carte presente sur la machine de compilation :

```bash
cmake -B build -G Ninja -DGGML_CUDA=ON -DGGML_NATIVE=OFF
cmake --build build --config Release -j
```

### Forcer une installation CUDA precise

Exemple avec une installation dans `/opt/cuda-11.7` :

```bash
cmake -B build -G Ninja \
  -DGGML_CUDA=ON \
  -DCMAKE_CUDA_COMPILER=/opt/cuda-11.7/bin/nvcc \
  -DCMAKE_INSTALL_RPATH="/opt/cuda-11.7/lib64;$ORIGIN" \
  -DCMAKE_BUILD_WITH_INSTALL_RPATH=ON

cmake --build build --config Release -j
```

### Forcer les architectures CUDA

Si `nvcc` detecte mal le GPU ou si vous voulez limiter le temps de build :

1. Trouver la compute capability de la carte sur la page NVIDIA.
2. Passer la liste a CMake.

Exemple RTX 3080 Ti et 4090 :

```bash
cmake -B build -G Ninja \
  -DGGML_CUDA=ON \
  -DCMAKE_CUDA_ARCHITECTURES="86;89"

cmake --build build --config Release -j
```

## 8. Lancer llama-server

### Avec un fichier GGUF local

```bash
./build/bin/llama-server -m /chemin/vers/modele.gguf --port 8080
```

### Avec offload GPU

```bash
./build/bin/llama-server -m /chemin/vers/modele.gguf -ngl 99 --port 8080
```

### Tester vite fait

```bash
curl http://127.0.0.1:8080/health
```

Interface web basique :

```text
http://127.0.0.1:8080
```

Endpoint type OpenAI :

```text
http://127.0.0.1:8080/v1/chat/completions
```

## 9. Verifications utiles

### Le binaire existe

```bash
ls build/bin/llama-server
```

### CMake a bien vu CUDA

```bash
grep -i cuda build/CMakeCache.txt
```

### Le runtime voit le GPU

```bash
./build/bin/llama-server --list-devices
```

### Test minimal du backend CUDA

```bash
./build/bin/llama-cli -m /chemin/vers/modele.gguf -ngl 99 -p "Bonjour"
```

## 10. Problemes frequents

### `nvcc: command not found`

- CUDA Toolkit non installe ou `PATH` incomplet
- verifier `nvcc --version`
- verifier `/usr/local/cuda-X.Y/bin`

### WSL : `nvidia-smi` manquant

- essayer `/usr/lib/wsl/lib/nvidia-smi`
- verifier le driver NVIDIA cote Windows
- verifier `wsl --update`

### WSL : installation CUDA casse le support GPU

- vous avez probablement installe un paquet qui tente d'ajouter le driver Linux
- dans WSL, preferer `WSL-Ubuntu` ou seulement `cuda-toolkit-X-Y`

### Erreur de compilation liee a GCC

- la version de GCC locale peut etre trop recente ou non supportee par la version de CUDA choisie
- verifier la matrice de compatibilite dans la doc CUDA Linux
- au besoin, utiliser une autre version de GCC et exporter `NVCC_CCBIN`

Exemple :

```bash
export NVCC_CCBIN=g++-13
```

### `nvcc warning : Cannot find valid GPU for '-arch=native'`

- faire un build non natif : `-DGGML_NATIVE=OFF`
- ou fixer `-DCMAKE_CUDA_ARCHITECTURES="86;89"`

### Plusieurs versions CUDA installees

- choisir explicitement le `nvcc` avec `-DCMAKE_CUDA_COMPILER=...`
- ne pas supposer que `/usr/local/cuda` pointe sur la bonne version

## Workflow de base

### Linux natif avec CUDA

```bash
sudo apt update
sudo apt install -y git cmake build-essential ninja-build
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update
sudo apt install -y cuda-toolkit-13-0
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build -G Ninja -DGGML_CUDA=ON
cmake --build build --config Release -j
./build/bin/llama-server -m /chemin/vers/modele.gguf -ngl 99 --port 8080
```

### WSL2 avec CUDA

```bash
/usr/lib/wsl/lib/nvidia-smi
sudo apt update
sudo apt install -y git cmake build-essential ninja-build
sudo apt install -y cuda-toolkit-13-0
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build -G Ninja -DGGML_CUDA=ON
cmake --build build --config Release -j
./build/bin/llama-server -m /chemin/vers/modele.gguf -ngl 99 --port 8080
```

## A retenir

- `llama-server` vient du build de `llama.cpp`.
- Pour Linux/WSL, CMake + Ninja + `-DGGML_CUDA=ON` couvre le cas standard.
- Sous WSL, ne jamais installer de driver Linux NVIDIA.
- Pour figer CUDA, preferer `cuda-toolkit-X-Y` plutot que `cuda-toolkit`.
- Si le build CUDA devient capricieux, forcer `CMAKE_CUDA_COMPILER` et `CMAKE_CUDA_ARCHITECTURES`.

## Bonus : installation dans /usr/local

- utile pour lancer `llama-server` sans rester dans le dossier de build
- pratique sur une VM, un serveur de formation ou une machine partagee

### Installation avec CMake

Configurer le prefixe d'installation :

```bash
cmake -B build -G Ninja -DGGML_CUDA=ON -DCMAKE_INSTALL_PREFIX=/usr/local
cmake --build build --config Release -j
sudo cmake --install build
```

### Installation sans reconfigurer

Si le build existe deja :

```bash
sudo cmake --install build --prefix /usr/local
```

### Verifier

```bash
which llama-server
llama-server --help
```

### Attention aux bibliotheques partagees

- si vous avez installe une version dynamique, `llama-server` depend aussi de fichiers `.so`
- supprimer le dossier source ou `build` peut casser le lancement si le binaire pointe encore vers ces bibliotheques
- l'erreur typique est : `libllama-server-impl.so: cannot open shared object file`

Verifier les dependances du binaire :

```bash
ldd $(which llama-server)
```

Si une lib est `not found`, il faut soit :

- reinstaller proprement avec `cmake --install`
- remettre le dossier de libs dans un chemin charge par le systeme
- ou reconstruire en statique

### Si `/usr/local/bin` n'est pas dans le PATH

```bash
export PATH=/usr/local/bin:$PATH
```

Ajout persistant :

```bash
echo 'export PATH=/usr/local/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### Desinstallation simple

Si vous voulez une desinstallation propre, preferer installer dans un prefixe dedie comme `/usr/local/llama.cpp`

### Variante plus propre avec prefixe dedie

```bash
cmake -B build -G Ninja -DGGML_CUDA=ON -DCMAKE_INSTALL_PREFIX=/usr/local/llama.cpp
cmake --build build --config Release -j
sudo cmake --install build
export PATH=/usr/local/llama.cpp/bin:$PATH
```

### Variante pour eviter ce probleme : build statique

Si vous voulez pouvoir supprimer plus facilement le dossier du projet apres installation :

```bash
cmake -B build -G Ninja \
  -DGGML_CUDA=ON \
  -DBUILD_SHARED_LIBS=OFF \
  -DCMAKE_INSTALL_PREFIX=/usr/local/llama.cpp

cmake --build build --config Release -j
sudo cmake --install build
```

- cette approche reduit la dependance a des `.so` installees separement
- elle est souvent plus robuste pour une VM de cours ou une installation simple
