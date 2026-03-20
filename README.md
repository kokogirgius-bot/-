# -
sudo apt update &amp;&amp; sudo apt upgrade -y sudo apt install docker.io docker-compose git -y sudo systemctl enable --now docker
git clone https://github.com/username/football-ai-project.git
cd football_ai_project
nano .env
# أضف البيانات التالية:
API_KEY=your_football_api_key
TELEGRAM_TOKEN=your_bot_token
docker-compose up --build -d
import requests
import sqlite3
import os
from dotenv import load_dotenv

load_dotenv()

def run_checks():
    print("🔍 بدء الفحص التشغيلي للنظام...")
    
    # 1. فحص الاتصال بـ API لكرة القدم
    api_key = os.getenv('API_KEY')
    url = "https://v3.football.api-sports.io/status"
    headers = {'x-rapidapi-key': api_key}
    
    try:
        res = requests.get(url, headers=headers, timeout=10)
        if res.status_code == 200:
            print("✅ اتصال API: سليم (المفتاح فعال)")
        else:
            print(f"❌ خطأ في API: كود الاستجابة {res.status_code}")
    except Exception as e:
        print(f"❌ فشل الاتصال بالإنترنت/API: {e}")

    # 2. فحص قاعدة البيانات
    try:
        conn = sqlite3.connect('football_data.db')
        cursor = conn.cursor()
        cursor.execute("SELECT name FROM sqlite_master WHERE type='table';")
        tables = cursor.fetchall()
        print(f"✅ قاعدة البيانات: متصلة (الجداول الموجودة: {len(tables)})")
        conn.close()
    except Exception as e:
        print(f"❌ خطأ في قاعدة البيانات: {e}")

    # 3. فحص ملفات النماذج (Model Files)
    model_path = 'models/final_rf_model.pkl'
    if os.path.exists(model_path):
        print("✅ ملفات الذكاء الاصطناعي: موجودة وجاهزة")
    else:
        print("⚠️ تحذير: ملف النموذج (.pkl) غير موجود في مجلد models/")

if __name__ == "__main__":
    run_checks()
