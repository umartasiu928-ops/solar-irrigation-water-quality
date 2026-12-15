# Sabke Dam (Mai'adua LGA, Katsina State) - Simple Python practice script

print("Sabke Dam Irrigation & Solar Check")

ph = float(input("Enter water pH (e.g. 6.8): "))
turbidity = input("Water clarity (low, medium, high): ").lower()
sun_hours = float(input("Hours of strong sun today: "))

print("\n--- Check Result ---")

if ph < 6.0:
    print("pH is low (acidic).")
elif ph > 7.5:
    print("pH is high (alkaline).")
else:
    print("pH looks normal (6.0 - 7.5).")

if turbidity == "high":
    print("High dirt/silt: clean pump strainer and check canals.")
elif turbidity == "medium":
    print("Medium dirt/silt: keep an eye on water flow.")
else:
    print("Low dirt/silt: water looks fairly clear.")

if sun_hours >= 6:
    print("Good sun today: good time for solar water pumping.")
elif sun_hours >= 3:
    print("Fair sun today: pump water during brightest hours.")
else:
    print("Low sun today: solar pumping may be weak.")
