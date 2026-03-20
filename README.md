# -
sudo apt update &amp;&amp; sudo apt upgrade -y sudo apt install docker.io docker-compose git -y sudo systemctl enable --now docker
git clone https://github.com/username/football-ai-project.git
cd football_ai_project
nano .env
# أضف البيانات التالية:
API_KEY=your_football_api_key
TELEGRAM_TOKEN=your_bot_token
docker-compose up --build -d
