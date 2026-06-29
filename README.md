import java.util.*;

public class ParkingService {

    Queue<ParkingSlot> availableSlots = new LinkedList<>();
    HashMap<String, Ticket> tickets = new HashMap<>();

    public ParkingService(int totalSlots) {

        for(int i=1;i<=totalSlots;i++) {
            availableSlots.add(new ParkingSlot(i));
        }
    }

    public void parkVehicle(Vehicle vehicle) {

        if(availableSlots.isEmpty()) {
            System.out.println("Parking Full");
            return;
        }

        ParkingSlot slot = availableSlots.poll();
        slot.occupy();

        Ticket ticket = new Ticket(vehicle.getVehicleNumber(),
                slot.getSlotNumber());

        tickets.put(vehicle.getVehicleNumber(), ticket);

        System.out.println("Vehicle Parked");
        System.out.println("Slot : " + slot.getSlotNumber());
    }

    public void removeVehicle(String vehicleNumber) {

        if(!tickets.containsKey(vehicleNumber)) {
            System.out.println("Vehicle Not Found");
            return;
        }

        Ticket ticket = tickets.remove(vehicleNumber);

        ParkingSlot slot = new ParkingSlot(ticket.getSlotNumber());

        availableSlots.offer(slot);

        System.out.println("Vehicle Removed");
    }

    public void displayParkedVehicles() {

        for(Ticket t : tickets.values()) {

            System.out.println(
                    t.getVehicleNumber() +
                    " Slot : " +
                    t.getSlotNumber()
            );
        }
    }
}
