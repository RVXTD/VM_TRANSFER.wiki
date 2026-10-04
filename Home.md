#! /usr/bin/env bash
# What does the User Want? Server or Client? -ras242, ixm;
echo "You are running an Automatic RabbitMQ installation. Please choose which version to install."
echo -e "1.Server \n2.Client"
while true; do
  read -p "Enter a number (or 'q' to quit): " num
  if [[ "$num" == "q" ]]; then
    echo "Setup exited by user."
    break
  elif [[ $num =~ ^[1-2]+$ ]]; then
    if [[ "$num" == "1" ]]; then
        wget https://github.com/MattToegel/IT490-2026/blob/main/RabbitMQServerSample.php
    elif [[ "$num" == "2" ]]; then
        wget https://github.com/MattToegel/IT490-2026/blob/main/RabbitMQClientSample.php
    fi
    #Installing aditional resources
    wget -O composer.json https://raw.githubusercontent.com/MattToegel/IT490-2026/main/composer.json
    wget -O testRabbitMQ.ini https://raw.githubusercontent.com/MattToegel/IT490-2026/main/testRabbitMQ.ini
    wget -O rabbitMQLib.inc https://raw.githubusercontent.com/MattToegel/IT490-2026/main/rabbitMQLib.inc
    wget -O RabbitMQServerSample.php https://raw.githubusercontent.com/MattToegel/IT490-2026/main/RabbitMQServerSample.php
wget -O RabbitMQClientSample.php https://raw.githubusercontent.com/MattToegel/IT490-2026/main/RabbitMQClientSample.php
  # update and install basic tools - ms3472
sudo apt update
sudo apt install -y curl git unzip software-properties-common

# add PHP 8.4 repo and install PHP - ms3472
sudo add-apt-repository -y ppa:ondrej/php
sudo apt update
sudo apt install -y php8.4-cli php8.4-mbstring php8.4-xml php8.4-curl php8.4-zip

# install and start RabbitMQ - ms3472
sudo apt install -y rabbitmq-server
sudo systemctl enable rabbitmq-server
sudo systemctl start rabbitmq-server

# install Composer if it's not installed yet - ms3472
if ! command -v composer > /dev/null; then
    curl -sS https://getcomposer.org/installer | php
    sudo mv composer.phar /usr/local/bin/composer
fi

# install PHP packages for the sample - ms3472
composer install
  echo "Setup done."
  break
  else
    echo "Invalid input. Please enter a number or 'q' to quit."
  fi
done