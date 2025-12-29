# lab2
try:
 nb1=0,nb2=0
 choix=0,a=0,s=0,m=0,d=0
 nb1= float(input("veuillez saisir le premier nombre"))
nb2= float(input("veuillez saisir le deuxième nombre"))
choix=int(input("Que vous voulez faire?"))
for i in ['1-Addition','2-     Soustraction','3-multiplication','4-Division']:
    print(i)
    
if choix ==1:
 s=nb1+nb2
 print(f"{nb1}+{nb2}={s}")
else:
 if choix ==2:
    a=nb1-nb2
    print(f"{nb1}-{nb2}={a}")
 else:
  if choix ==3:
     m=nb1*nb2
     print(f"{nb1}*{nb2}={m}")
  else:
     if choix==4 and nb2!=0:
        d=nb1/nb2
        print(f"{nb1}\{nb2}={d}")
     else:
      print("la division sur zéro est impossible")
except ValueError:
  print("saisir invalide.Try again")

  try:
    celsius = float(input("Entrez la température en Celsius : "))

    fahrenheit = celsius * 9/5 + 32
    kelvin = celsius + 273.15

    print(f"{celsius}°C = {fahrenheit}°F = {kelvin}K")

    choix = input("Sens de conversion (c: Celsius vers Fahrenheit, f: Fahrenheit vers Celsius) : ").lower()

    if choix == 'c':
        c = float(input("Celsius : "))
        f = c * 9/5 + 32
        print(f"{c}°C = {f}°F")
    elif choix == 'f':
        f = float(input("Fahrenheit : "))
        c = (f - 32) * 5/9
        print(f"{f}°F = {c:.2f}°C")

except ValueError:
    print("Erreur : Veuillez entrer un nombre valide.")

    text = input("Entrez un mot ou une phrase : ")

length = len(text)
upper_text = text.upper()
lower_text = text.lower()
reversed_text = text[::-1]

print(f"Longueur : {length}")
print(f"Majuscules : {upper_text}")
print(f"Minuscules : {lower_text}")
print(f"Inversion : {reversed_text}")

if text.lower().replace(" ", "") == reversed_text.lower().replace(" ", ""):
    print("C'est un palindrome")
else:
    print("Ce n'est pas un palindrome")

# Illustration du point (d)
original_text = text
modified_text = text.upper()

print(f"Originale : {original_text}")
print(f"Modifiée : {modified_text}")