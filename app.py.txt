 ========================== 
# IMPORTING LIBRARIES 
# ========================== 
from deep_translator import GoogleTranslator 
from datetime import datetime 
# ========================== 
# PROJECT TITLE 
# ========================== 
print("=" * 50) 
print("      LANGUAGE TRANSLATOR PROJECT") 
print("=" * 50) 
# ========================== 
# USER INPUT + LIST 
# ========================== 
languages = [ 
    "en - English", 
    "te - Telugu", 
    "hi - Hindi", 
    "fr - French", 
    "es - Spanish", 
     "de - German" 
] 
name = input("Enter your name: ") 
print("\nAvailable Languages:") 
for lang in languages: 
    print(lang) 
text = input("\nEnter text to translate: ") 
target_lang = input("Enter target language code: ") 
# ==========================# IF ELSE 
# ========================== 
if len(text) > 0: 
    print("\nTranslation Started...") 
else: 
    print("\nText cannot be empty!") 
# ========================== 
# FUNCTION 
# ========================== 
def translate_text(text, language): 
    return GoogleTranslator( 
        source="auto", 
        target=language
         ).translate(text) 
# ========================== 
# TRANSLATION + EXCEPTION HANDLING 
# ========================== 
result = "Translation Failed" 
try: 
    result = translate_text(text, target_lang) 
    print("\nTranslated Text:") 
    print(result) 
except Exception: 
    print("\nInvalid Language Code or Network Error!") 
# ========================== 
# DICTIONARY + DATE & TIME 
# ========================== 
current_time = datetime.now() 
translation_info = { 
    "Original Text": text, 
    "Translated Text": result, 
    "Target Language": target_lang, 
    "Date & Time": str(current_time) 
}print("\nTranslation Details:")
for key, value in translation_info.items(): 
    print(key, ":", value) 
# ========================== 
# FILE HANDLING 
# ========================== 
with open( 
    "translation_history.txt", 
    "a", 
    encoding="utf-8" 
) as file: 
    file.write("\n") 
    file.write("=" * 50 + "\n") 
    file.write("Name : " + name + "\n") 
    file.write("Original Text : " + text + "\n") 
    file.write("Translated Text : " + result + "\n") 
    file.write("Target Language : " + target_lang + "\n") 
    file.write("Date & Time : " + str(current_time) + "\n") 
    file.write("=" * 50 + "\n") 
print("\nTranslation saved to translation_history.txt") 
# ========================== 
# WHILE LOOP
# ========================== 
count = 1 
while count <= 1: 
    print("Thank you for using Translator") 
    count += 1 
# ========================== 
# PROGRAM END 
# ========================== 
print("\nProgram Completed Successfully!") 
