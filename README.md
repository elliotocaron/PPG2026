# PPG2026
Hello! I'll be documenting the process of creating a PPG here, as well as writing a guide on roadblocks I hit so you can avoid them if you want to make your own. First, my supplies list:
  1 x Sparkfun RedBoard
  1 x 10x30 Breadboard
  1 x Infrared LED Diode
  1 x Infrared Photoreceptor
  1 x LM358 DIP-8 Chip
  1 x 560NF Ceramic capacitor, I used
    5 x 100NF Ceramic capacitors
    1 x 47NF Ceramic capacitor
  1 x 10NF Ceramic Capacitor
  1 x 10UF Electrolytic Capacitor
  1 x 330 Ohm resistor
  3 x 1M Ohm resistor
  1 x 10K Ohm resistor
  1 x 1K Ohm resistor
  9 x Male to male jumper cables (I needed 13)
  4 x Male to female jumper cables
  Adaptor to plug into laptop

I also used a ToyBox 3D printer and SolidWorks to print a holster for the LED and photoreceptor, as well as 2 rubber bands to hold it together, and air dry clay to firmly mount the two parts together.

This is the code I used, I use the commented code when I am getting a lot of noise in the result- I've found that it smooths it out.


  void setup() {
    Serial.begin(9600);
  
  }

  void loop() {
    //int sum = 0;
    //int val = 0;
    //for (int i = 0; i < 10; i++){
    //  val = analogRead(A0);
    //  sum += val;
    //  delay(10);
    //}
    //Serial.println(sum/10);
    int val = analogRead(A0);
    Serial.println(val);
    delay(100);
  }

I also had to change the 1K Ohm resistor to another 10K Ohm resistor because the 11x gain was maxing out my analog port. The data coming out of stage one is still quite noisy so I'm considering increasing capacitance before the signal is sent to stage 2.
