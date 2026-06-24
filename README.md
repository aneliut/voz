import sounddevice as sd
import numpy as np
import scipy.io.wavfile as wav
import speech_recognition as sr
from deep_translator import GoogleTranslator
import random

# === 1. CONFIGURACIÓN DE DIFICULTAD ===
print("--- BIENVENIDO AL JUEGO DE PRONUNCIACIÓN ---")
print("Selecciona tu nivel de dificultad para empezar:")
print("1 - Facil (Palabras cortas)")
print("2 - Dificil (Palabras largas)")

opcion = input("Escribe 1 o 2: ")

if opcion == "2":
    words_spanish = ["edificio", "ventana", "computadora", "electrodomestico"]
    print("Modo DIFICIL activado. ¡Buena suerte!")
else:
    words_spanish = ["manzana", "casa", "perro", "gato", "libro", "mesa", "silla"]
    print("Modo FACIL activado. ¡Vamos a practicar!")

# === VARIABLES DEL JUEGO ===
duration = 5  # segundos de grabación
sample_rate = 44100
Jugar = True
points = 0
rondas = 0  # Para contar las rondas jugadas

# === 2. BUCLE PRINCIPAL ===
while Jugar:
    rondas += 1
    palabra = random.choice(words_spanish)
    print("\n" + "="*40)
    print(f"RONDA {rondas}")
    print(f"Palabra a pronunciar en INGLES: {palabra.upper()}")
    print("="*40)
    
    print("Prepaerese... ¡Habla inmediatamente cuando lea 'HABLA AHORA'!")
    input("Presiona ENTER cuando estes listo para empezar a grabar...")
    
    print("¡¡HABLA AHORA!!")
    
    # Grabacion de audio (con la indentacion corregida)
    recording = sd.rec(
        int(duration * sample_rate), 
        samplerate=sample_rate, 
        channels=1, 
        dtype="int16"
    )
    sd.wait() # esperando a que termine la grabación
    print("Grabacion completa, ahora reconociendo...")
    
    # Guardar el archivo de audio
    wav.write("output.wav", sample_rate, recording)
    
    recognizer = sr.Recognizer()
    with sr.AudioFile("output.wav") as source:
        audio = recognizer.record(source)
        
    try:
        # Reconoce lo que el usuario hablo en ingles
        text = recognizer.recognize_google(audio, language="en")
        print(f"Dijiste: {text}")
        
        # Traduce la palabra de la lista para comparar
        result = GoogleTranslator(source='es', target='en').translate(palabra)
        
        if text.lower().strip() == result.lower().strip():
            print("¡Correcto! Excelente pronunciacion. +1 punto")
            points += 1
        else:
            print(f"Incorrecto. Se esperaba: {result}")
            
    except sr.UnknownValueError:
        print("No se pudo reconocer el habla. ¿Hablaste muy quedito?")
        
    # === 3. LOGISTICA DE FIN DEL JUEGO ===
    print(f"Puntos actuales: {points}/{rondas}")
    
    jugarsn = input("\n¿Quieres seguir practicando? (s/n): ")
    if jugarsn.lower() != "s":
        Jugar = False

# === 4. REPORTE FINAL ===
print("\n" + "="*40)
print("¡JUEGO TERMINADO!")
print(f"Tu puntuacion final es: {points} puntos de {rondas} palabras intentadas.")
print("Gracias por jugar. ¡Sigue practicando!")
print("="*40)
