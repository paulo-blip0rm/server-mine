sudo apt update && sudo apt install openjdk-8-jre y
# Atualizar sistema e instalar Java 8
sudo apt update && sudo apt install openjdk-8-jre -y

# Criar pasta do servidor
mkdir minecraft-server-1.16.5
cd minecraft-server-1.16.5

# Baixar servidor oficial Minecraft 1.16.5
wget https://launcher.mojang.com/v1/objects/1b557e7b033b583cd9f66746b7a9ab1ec1673ced/server.jar
mv server.jar minecraft_server.1.16.5.jar

# Aceitar EULA automaticamente
echo "eula=true" > eula.txt

# Criar script de inicialização
echo '#!/bin/bash
java -Xms1G -Xmx2G -jar minecraft_server.1.16.5.jar nogui' > start.sh

# Dar permissão ao script
chmod +x start.sh

# Iniciar servidor
./start.sh
