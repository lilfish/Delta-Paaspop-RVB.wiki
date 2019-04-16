# Raspberry Pi Documentation

Since we decided to use sound after our last feedback moment, we decided on working with a raspberry pi. The reason for this is that a raspberry pi 3B+ already has wifi and the needed libraries to make the wifi work. The second reason for this is because the raspberry pi has an audio input which can be used to play sound on speakers.

The raspberry pi code can be devided in a few items. These are:
* Making requests (over wifi)
* The buttons
* Playing sound files
* Playing text to speech files
* Asyncio

## Making a request
For making request we use the library ``request``. There are two strings called `URL` and `POST_URL` on line 14 and 15. These strings contain the IP and Port to send POST or GET requests to.

```python
URL = "http://192.168.1.139:3000/rasp_kewstie"
POST_URL = "http://192.168.1.139:3000/give_data"
``` 

When setting up the raspberry pi on Paaspop, these lines will have to be changed to the correct IP and Port.

Making a request is done in a Try. We do it like this because if the raspberry pi can't connect the first time, the program won't crash immediately. 
There are two functions that use a GET and POST request called ``krijgKwestie()`` and ``verstuurInfo()``. The functions look like this:

```python
def krijgKwestie():
    try:
        r = requests.get(url = URL) 
        data = r.json() 
        return data
    except requests.exceptions.RequestException as e:  # This is the correct syntax
        print(e)
        return False

# vertsuur de int rood & blauw naar de server in de body
def verstuurInfo():
    global rood
    global blauw
    print("Verstuur info functie")
    print("rood: " + str(rood))
    print("blauw: " + str(blauw))
    try:
        r = requests.post(POST_URL, data = {'rood':rood, 'blauw':blauw})

        # als de server niet met 200 reageerd, is er iets mis en laten branden we een rood lampje
        if not "200" in str(r):
            redLight()
        else:
            rood = 0
            blauw = 0
    except requests.exceptions.RequestException as e:  # This is the correct syntax
        print(e)
```

For more information about the library ``request`` you can look [here](http://docs.python-requests.org/en/master/user/quickstart/)

## The buttons
To connect the buttons to the raspberry pi we use the library ``RPi.GPIO as GPIO``. We setup the buttons on line 17 till 20 and it looks like this:

```python
GPIO.setwarnings(False) # Ignore warning for now
GPIO.setmode(GPIO.BOARD) # Use physical pin numbering
GPIO.setup(10, GPIO.IN, pull_up_down=GPIO.PUD_DOWN) # Set pin 10 to be an input pin and set initial value to be pulled low (off)
GPIO.setup(12, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)
```

When the python code is run the buttons will be activated on line 148 and 149 and looks like this:
```python
GPIO.add_event_detect(10,GPIO.RISING,callback=button_callback) # Setup event on pin 10 rising edge
GPIO.add_event_detect(12,GPIO.RISING,callback=button_callback2)
```

When the python code is stopped the GPIO pins will be cleaned up to not break the python on line 157 with this line: ``gp.cleanup()`` 

For more information about the library ``GPIO`` you can look [here](https://sourceforge.net/p/raspberry-gpio-python/wiki/BasicUsage/)

## Playing sound files
To play a sound file we use two libraries. These are: 
``sounddevice as sd`` and ``soundfile as sf``.

In the python code there is one function to play a sound. This function is called ``def Play(file_path)`` and looks like this:
```python
def play(file_path):
    data, fs = sf.read(file_path)
    sd.play(data, fs)
    sd.wait() 

```

To play a sound you can just call this function with a sound file path.
The sound files can be found in the folder ``recordings``.

For more information about the library ``sounddevice`` you can look [here](https://python-sounddevice.readthedocs.io/en/0.3.12/). And for more information about the library ``soundfile`` you can look [here](https://pypi.org/project/SoundFile/)

## Playing text to speech files
To play a string as text to speech we use the library ``pyttsx3``. The reason we use this library is because it can operate offline with the use of an speak engine. We use the engine eSpeak since it's crossplatform for windows, mac and linux.

We use this library in the ``omroep()`` function which looks like this:
```python
def omroep():
    print("Omroep functie")
    # Init de engine en zet properties
    engine = pyttsx3.init()
    voices = engine.getProperty('voices')
    
    # engine.setProperty('voice', 'HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Speech\Voices\Tokens\eSpeak_3')
    engine.setProperty('rate', 120)
    for voice in voices:
            if voice.name == u'dutch':
                print("Dutch found")
                engine.setProperty('voice', voice.id)
                break

    # krijg de kwestie
    data = krijgKwestie()
    if not data == False:
    
        
        # Start met eerste wav file
        play("recordings/Recording (3).wav")

        # zeg de kwestie
        engine.say(data['kwestie'])
        engine.runAndWait()

        # speel tweede wav file
        play("recordings/Recording (4).wav")

        # zeg rood-antwoord
        engine.say(data['rood_vraag'])
        engine.runAndWait()

        # speel derde wav file
        play("recordings/Recording (5).wav")

        # zeg blauw-antwoord
        engine.say(data['blauw_vraag'])
        engine.runAndWait()

        # speel laatste wav file
        play("recordings/Recording (6).wav")
    else:
        engine.say("Geen connectie met de server! Schakel hulp in!")
        engine.runAndWait()
```

In this function you can see that we initialize ``pyttsx3``. After this we check if there is a dutch TTS file we can use to broadcast the string. After this we call the ``krijgKwesti()`` function to get the (string) data we want to broadcast.

To play a string we use this line of code: ``engine.say(data['kwestie'])`` where ``data['kwestie']`` is a string with the question we want people to vote on.

For more information about the library ``pyttsx3`` you can look [here](https://github.com/nateshmbhat/pyttsx3)

## Asyncio

Because we want the program to always count how many people voted we use the library ``Asyncio``. This enables us to count people who pressed one of the two buttons while also being able to get the data, send the data and broadcast on the speakers.

For more information about the library ``Asyncio`` you can look [here](https://docs.python.org/3/library/asyncio.html)