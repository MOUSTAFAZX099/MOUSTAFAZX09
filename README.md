import random
import time

# =============================
# إعدادات اللعبة
# =============================
player_health = 3
inventory = []
game_over = False

def slow_print(text):
    for char in text:
        print(char, end="", flush=True)
        time.sleep(0.03)
    print()

def monster_attack():
    global player_health
    chance = random.randint(1, 4)
    if chance == 1:
        player_health -= 1
        slow_print("👾 الوحش هاجمك! خسرت حياة!")
        slow_print(f"❤️ حياتك المتبقية: {player_health}")

def door_code_puzzle(correct_code):
    attempts = 3
    while attempts > 0:
        guess = input("🔢 ادخل الكود: ")
        if guess == correct_code:
            slow_print("✅ تم فتح الباب!")
            return True
        else:
            attempts -= 1
            slow_print(f"❌ خطأ! تبقى {attempts} محاولة.")
    return False

# =============================
# بداية اللعبة
# =============================
slow_print("🏭 مرحباً بك في مصنع الألعاب المهجور...")
time.sleep(1)
slow_print("يجب عليك الهروب قبل أن يمسك بك الوحش!\n")

# =============================
# المرحلة الأولى
# =============================
slow_print("🚪 وصلت إلى الباب الأول.")
code1 = str(random.randint(1000, 9999))

slow_print("وجدت ورقة مكتوب عليها الكود...")
print(f"(للتجربة الكود هو: {code1})")  # احذف هذا السطر لو تريدها صعبة

if not door_code_puzzle(code1):
    slow_print("💀 فشلت في فتح الباب!")
    game_over = True

if not game_over:
    monster_attack()

# =============================
# المرحلة الثانية
# =============================
if player_health > 0 and not game_over:
    slow_print("\n🔋 وصلت إلى غرفة الكهرباء.")
    slow_print("عليك اختيار السلك الصحيح لتشغيل الطاقة.")
    choice = input("اختر سلك (احمر / ازرق / اخضر): ")

    correct_wire = random.choice(["احمر", "ازرق", "اخضر"])

    if choice == correct_wire:
        slow_print("⚡ تم تشغيل الكهرباء!")
    else:
        slow_print("💥 صدمة كهربائية!")
        player_health -= 1
        slow_print(f"❤️ حياتك المتبقية: {player_health}")

    monster_attack()

# =============================
# المرحلة الثالثة
# =============================
if player_health > 0:
    slow_print("\n🚨 الباب الأخير أمامك!")
    code2 = "0859"

    if door_code_puzzle(code2):
        slow_print("\n🎉 لقد هربت من المصنع بنجاح!")
    else:
        slow_print("\n👾 الوحش أمسك بك عند الباب الأخير!")
        player_health = 0

# =============================
# نهاية اللعبة
# =============================
if player_health <= 0:
    slow_print("\n💀 انتهت اللعبة...")
else:
    slow_print("\n🏆 فزت باللعبة!")

