from kivy.app import App
from kivy.uix.label import Label
from kivy.clock import Clock
from plyer import compass, gps

class GeodeticCompassApp(App):
    def build(self):
        self.label = Label(text="Initializing...", font_size='18sp', halign="center")
        self.current_declination = -12.5 # Default or fetched via GPS
        
        try:
            compass.enable()
            # GPS start logic omitted for brevity, same as previous
        except:
            self.label.text = "Sensors unavailable"

        Clock.schedule_interval(self.update_compass, 1 / 20)
        return self.label

    def get_quadrant_bearing(self, degrees):
        """Converts 0-360 azimuth to quadrant bearing string."""
        degrees = degrees % 360
        
        if 0 <= degrees < 90:
            return f"N {degrees:.1f}° E"
        elif 90 <= degrees < 180:
            return f"S {180 - degrees:.1f}° E"
        elif 180 <= degrees < 270:
            return f"S {degrees - 180:.1f}° W"
        else:
            return f"N {360 - degrees:.1f}° W"

    def update_compass(self, dt):
        if compass.field:
            # 1. Get raw magnetic heading
            mag_heading = compass.field[0] 
            
            # 2. Adjust for declination (True North)
            true_heading = (mag_heading + self.current_declination) % 360
            
            # 3. Get Quadrant format
            quadrant_str = self.get_quadrant_bearing(true_heading)
            
            self.label.text = (
                f"True Heading: {true_heading:.1f}°\n"
                f"[ {quadrant_str} ]\n\n"
                f"Declination: {self.current_declination}°"
            )

if __name__ == "__main__":
    GeodeticCompassApp().run()
