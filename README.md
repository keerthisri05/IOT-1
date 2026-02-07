import random
import time
import json
from datetime import datetime

class IoTEdgeGateway:
    def __init__(self, gateway_id, location):
        self.gateway_id = gateway_id
        self.location = location
        self.firmware_version = "2.1.0"

    def read_sensors(self):
        """
        Simulates hardware interrupts from connected sensors.
        Agriculture: Soil Moisture (%)
        Aquaculture: Dissolved Oxygen (mg/L)
        """
        return {
            "agri_soil_moisture": round(random.uniform(20.0, 60.0), 2),
            "aqua_dissolved_oxygen": round(random.uniform(4.0, 9.0), 2),
            "temp_celsius": round(random.uniform(22.0, 28.0), 1)
        }

    def process_edge_logic(self, data):
        """
        Demonstrates 'Edge Computing'. 
        Checks for critical thresholds before cloud transmission.
        """
        alerts = []
        # Aquaculture Critical Check: DO below 5.0 mg/L is dangerous for fish
        if data["aqua_dissolved_oxygen"] < 5.0:
            alerts.append("CRITICAL: LOW OXYGEN DETECTED - ACTIVATE AERATORS")
        
        # Agriculture Critical Check: Soil moisture below 30%
        if data["agri_soil_moisture"] < 30.0:
            alerts.append("WARNING: LOW SOIL MOISTURE - START IRRIGATION")
            
        return alerts

    def transmit_to_cloud(self, payload):
        """Simulates sending data via MQTT/LoRaWAN to a cloud platform."""
        print(f"\n[GATEWAY {self.gateway_id}] Transmitting to Cloud...")
        print(f"Payload: {json.dumps(payload, indent=2)}")
        # In a real system, you'd use 'paho-mqtt' or 'requests' here.
        return True

    def run_mission(self, duration_cycles=5):
        """Main operational loop of the IoT device."""
        print(f"Gateway {self.gateway_id} Initialized. Location: {self.location}")
        
        for i in range(duration_cycles):
            raw_data = self.read_sensors()
            alerts = self.process_edge_logic(raw_data)
            
            payload = {
                "timestamp": datetime.now().isoformat(),
                "device_info": {"id": self.gateway_id, "ver": self.firmware_version},
                "sensors": raw_data,
                "status": "ALERT" if alerts else "NOMINAL",
                "active_alerts": alerts
            }
            
            self.transmit_to_cloud(payload)
            time.sleep(2) # Wait between sensor polling

if __name__ == "__main__":
    gateway = IoTEdgeGateway("GW-INDIA-SOUTH-04", "Field_Sector_7")
    gateway.run_mission()# IOT-1
