# java-programming-
import java.io.*;
import java.util.*;
import java.time.*;
import java.time.format.DateTimeFormatter;

class Vehicle implements Serializable {
    private static final long serialVersionUID = 1L;

    String number;
    String owner;
    String type;
    int slot;
    LocalDateTime entryTime;
    LocalDateTime exitTime;
    double fee;
    boolean active;

    Vehicle(String number, String owner, String type, int slot) {
        this.number = number;
        this.owner = owner;
        this.type = type;
        this.slot = slot;
        this.entryTime = LocalDateTime.now();
        this.exitTime = null;
        this.fee = 0;
        this.active = true;
    }
}

public class SmartParkingSystem {

    static final int TOTAL_SLOTS = 10;
    static final String FILE_NAME = "parking.dat";

    static ArrayList<Vehicle> vehicles = new ArrayList<>();

    static Scanner sc = new Scanner(System.in);

    static DateTimeFormatter formatter =
            DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm:ss");

    static void loadData() {
        try (ObjectInputStream in =
                     new ObjectInputStream(new FileInputStream(FILE_NAME))) {

            vehicles = (ArrayList<Vehicle>) in.readObject();

        } catch (FileNotFoundException e) {
            vehicles = new ArrayList<>();
        } catch (Exception e) {
            System.out.println("Unable to load data!");
            vehicles = new ArrayList<>();
        }
    }

    static void saveData() {
        try (ObjectOutputStream out =
                     new ObjectOutputStream(new FileOutputStream(FILE_NAME))) {

            out.writeObject(vehicles);

        } catch (IOException e) {
            System.out.println("Unable to save data!");
        }
    }

    static int findVehicle(String number) {
        for (int i = 0; i < vehicles.size(); i++) {
            Vehicle v = vehicles.get(i);

            if (v.active && v.number.equalsIgnoreCase(number)) {
                return i;
            }
        }
        return -1;
    }

    static int getAvailableSlot() {
        for (int slot = 1; slot <= TOTAL_SLOTS; slot++) {
            boolean occupied = false;

            for (Vehicle v : vehicles) {
                if (v.active && v.slot == slot) {
                    occupied = true;
                    break;
                }
            }

            if (!occupied) {
                return slot;
            }
        }
        return -1;
    }

    static void addVehicle() {
        System.out.println("\n--- VEHICLE ENTRY ---");

        System.out.print("Enter Vehicle Number: ");
        String number = sc.nextLine().trim();

        if (number.isEmpty()) {
            System.out.println("Invalid vehicle number!");
            return;
        }

        if (findVehicle(number) != -1) {
            System.out.println("Vehicle already parked!");
            return;
        }

        int slot = getAvailableSlot();

        if (slot == -1) {
            System.out.println("Parking is FULL!");
            return;
        }

        System.out.print("Enter Owner Name: ");
        String owner = sc.nextLine().trim();

        if (owner.isEmpty()) {
            System.out.println("Invalid owner name!");
            return;
        }

        System.out.print("Enter Vehicle Type (Car/Bike): ");
        String type = sc.nextLine().trim();

        if (type.isEmpty()) {
            System.out.println("Invalid vehicle type!");
            return;
        }

        Vehicle v = new Vehicle(number, owner, type, slot);

        vehicles.add(v);
        saveData();

        System.out.println("\nVehicle parked successfully!");
        System.out.println("Allocated Parking Slot: " + slot);
    }

    static void displayVehicles() {
        System.out.println("\n--- CURRENT PARKING DETAILS ---");

        boolean found = false;

        for (Vehicle v : vehicles) {
            if (v.active) {
                System.out.println("\nVehicle Number: " + v.number);
                System.out.println("Owner Name: " + v.owner);
                System.out.println("Vehicle Type: " + v.type);
                System.out.println("Parking Slot: " + v.slot);
                System.out.println("Entry Time: " +
                        v.entryTime.format(formatter));

                found = true;
            }
        }

        if (!found) {
            System.out.println("No vehicles currently parked.");
        }
    }

    static void showSlots() {
        System.out.println("\n--- PARKING SLOT STATUS ---");

        int available = 0;
        int occupied = 0;

        for (int slot = 1; slot <= TOTAL_SLOTS; slot++) {
            boolean isOccupied = false;

            for (Vehicle v : vehicles) {
                if (v.active && v.slot == slot) {
                    isOccupied = true;
                    break;
                }
            }

            if (isOccupied) {
                System.out.printf("Slot %02d : OCCUPIED%n", slot);
                occupied++;
            } else {
                System.out.printf("Slot %02d : AVAILABLE%n", slot);
                available++;
            }
        }

        System.out.println("\nTotal Slots: " + TOTAL_SLOTS);
        System.out.println("Occupied: " + occupied);
        System.out.println("Available: " + available);
    }

    static void searchVehicle() {
        System.out.print("\nEnter Vehicle Number to Search: ");
        String number = sc.nextLine().trim();

        int index = findVehicle(number);

        if (index == -1) {
            System.out.println("Currently parked vehicle not found!");
            return;
        }

        Vehicle v = vehicles.get(index);

        System.out.println("\nVehicle Found!");
        System.out.println("Owner: " + v.owner);
        System.out.println("Type: " + v.type);
        System.out.println("Slot: " + v.slot);
    }

    static void updateVehicle() {
        System.out.print("\nEnter Vehicle Number: ");
        String number = sc.nextLine().trim();

        int index = findVehicle(number);

        if (index == -1) {
            System.out.println("Vehicle not found!");
            return;
        }

        Vehicle v = vehicles.get(index);

        System.out.print("Enter New Owner Name: ");
        String owner = sc.nextLine().trim();

        if (owner.isEmpty()) {
            System.out.println("Invalid owner name!");
            return;
        }

        System.out.print("Enter New Vehicle Type: ");
        String type = sc.nextLine().trim();

        if (type.isEmpty()) {
            System.out.println("Invalid vehicle type!");
            return;
        }

        v.owner = owner;
        v.type = type;

        saveData();

        System.out.println("Vehicle details updated successfully!");
    }

    static void exitVehicle() {
        System.out.print("\nEnter Vehicle Number: ");
        String number = sc.nextLine().trim();

        int index = findVehicle(number);

        if (index == -1) {
            System.out.println("Vehicle not found!");
            return;
        }

        Vehicle v = vehicles.get(index);

        v.exitTime = LocalDateTime.now();

        long seconds = Duration.between(
                v.entryTime, v.exitTime).getSeconds();

        long hours = (seconds + 3599) / 3600;

        if (hours < 1) {
            hours = 1;
        }

        v.fee = hours * 20.0;
        v.active = false;

        System.out.println("\n--- PARKING BILL ---");
        System.out.println("Vehicle Number: " + v.number);
        System.out.println("Parking Slot: " + v.slot);

        System.out.println("Entry Time: " +
                v.entryTime.format(formatter));

        System.out.println("Exit Time: " +
                v.exitTime.format(formatter));

        System.out.println("Parking Duration: " + hours + " hour(s)");

        System.out.printf("Total Fee: Rs. %.2f%n", v.fee);

        saveData();

        System.out.println("Vehicle exit completed successfully!");
    }

    static void deleteRecord() {
        System.out.print("\nEnter Vehicle Number to Delete: ");
        String number = sc.nextLine().trim();

        int index = -1;

        for (int i = 0; i < vehicles.size(); i++) {
            Vehicle v = vehicles.get(i);

            if (!v.active && v.number.equalsIgnoreCase(number)) {
                index = i;
                break;
            }
        }

        if (index == -1) {
            System.out.println("Completed record not found!");
            return;
        }

        vehicles.remove(index);
        saveData();

        System.out.println("Record deleted successfully!");
    }

    static void parkingHistory() {
        System.out.println("\n--- PARKING HISTORY ---");

        boolean found = false;

        for (Vehicle v : vehicles) {
            if (!v.active) {
                System.out.println("\nVehicle Number: " + v.number);
                System.out.println("Owner: " + v.owner);
                System.out.println("Slot: " + v.slot);

                System.out.printf("Fee: Rs. %.2f%n", v.fee);

                System.out.println("Entry: " +
                        v.entryTime.format(formatter));

                System.out.println("Exit: " +
                        v.exitTime.format(formatter));

                found = true;
            }
        }

        if (!found) {
            System.out.println("No parking history available.");
        }
    }

    public static void main(String[] args) {

        loadData();

        int choice;

        do {
            System.out.println("\n====================================");
            System.out.println("   SMART PARKING MANAGEMENT SYSTEM");
            System.out.println("====================================");

            System.out.println("1. Vehicle Entry");
            System.out.println("2. Vehicle Exit");
            System.out.println("3. View Parked Vehicles");
            System.out.println("4. View Parking Slot Status");
            System.out.println("5. Search Vehicle");
            System.out.println("6. Update Vehicle Details");
            System.out.println("7. Delete Completed Record");
            System.out.println("8. Parking History");
            System.out.println("9. Exit");

            System.out.print("\nEnter Your Choice: ");

            String input = sc.nextLine().trim();

            try {
                choice = Integer.parseInt(input);
            } catch (NumberFormatException e) {
                choice = -1;
            }

            switch (choice) {

                case 1:
                    addVehicle();
                    break;

                case 2:
                    exitVehicle();
                    break;

                case 3:
                    displayVehicles();
                    break;

                case 4:
                    showSlots();
                    break;

                case 5:
                    searchVehicle();
                    break;

                case 6:
                    updateVehicle();
                    break;

                case 7:
                    deleteRecord();
                    break;

                case 8:
                    parkingHistory();
                    break;

                case 9:
                    saveData();
                    System.out.println(
                            "Thank you for using the system!");
                    break;

                default:
                    System.out.println(
                            "Invalid choice! Try again.");
            }

        } while (choice != 9);

        sc.close();
    }
}