# AI-Voice-Assistant
import speech_recognition as sr
import pyttsx3
import datetime
import webbrowser

# Initialize voice engine
engine = pyttsx3.init()

# Voice response function
def speak(text):
    print("Assistant:", text)
    engine.say(text)
    engine.runAndWait()

# Listen to user
def listen():
    recognizer = sr.Recognizer()

    with sr.Microphone() as source:

        print("Listening...")
        recognizer.adjust_for_ambient_noise(source)

        audio = recognizer.listen(source)

    try:
        command = recognizer.recognize_google(audio)

        print("You:", command)

        return command.lower()

    except sr.UnknownValueError:

        speak("Sorry, I did not understand.")

        return ""

    except sr.RequestError:

        speak("Speech recognition service is unavailable.")

        return ""

# Main assistant
def voice_assistant():

    speak("Hello! Welcome to your voice assistant.")

    while True:

        command = listen()

        if "hello" in command:

            speak("Hello! How can I help you?")

        elif "time" in command:

            current_time = datetime.datetime.now()

            time = current_time.strftime("%I:%M %p")

            speak("The current time is " + time)

        elif "date" in command:

            today = datetime.datetime.now()

            date = today.strftime("%d %B %Y")

            speak("Today's date is " + date)

        elif "open google" in command:

            speak("Opening Google")

            webbrowser.open("https://www.google.com")

        elif "open youtube" in command:

            speak("Opening YouTube")

            webbrowser.open("https://www.youtube.com")

        elif "search" in command:

            search_query = command.replace("search", "", 1).strip()

            if search_query:

                speak("Searching Google")

                webbrowser.open(
                    "https://www.google.com/search?q="
                    + search_query.replace(" ", "+")
                )

        elif "stop" in command or "exit" in command:

            speak("Goodbye! Have a nice day.")

            break

        elif command:

            speak("Sorry, I cannot perform that task.")

# Start program
if __name__ == "__main__":

    voice_assistant()
