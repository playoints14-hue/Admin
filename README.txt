Emirates Admin - ফাইল বসানোর নিয়ম

1. index.html        -> সাইটের মূল ফোল্ডারে রাখুন (Render ও GitHub-এ এই নামেই)
2. render.yaml       -> রিপোজিটরির মূল ফোল্ডারে রাখুন
3. keepalive.yml     -> রিপোজিটরিতে .github/workflows/ ফোল্ডারে রাখুন

keepalive.yml কাজ করার জন্য GitHub-এ Settings > Secrets and variables > Actions-এ
RENDER_DEPLOY_HOOK নামে একটি secret যোগ করুন (Render-এর Deploy Hook URL)।
