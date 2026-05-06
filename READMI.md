# solucion 

```java
float pi = 3;
    int num = (int)pi;  
    public static void main(String[] args) {
        // Creamos los participantes
        Persona vendedor = new Persona("Juan Pérez", "33444555") {};
        Persona comprador = new Persona("Ana García", "40111222") {};

        // Creamos los vehículos (Aplicando Polimorfismo)
        Vehiculo auto1 = new Auto("Toyota", "Corolla", 33000000, 4);
        Vehiculo moto1 = new Moto("Honda", "CB500F", 5400000, 500);

        // Registramos la venta de un Auto
        Venta factura1 = new Venta(vendedor, comprador, auto1);

        System.out.println("--- Procesando Venta de Concesionaria ---");
        factura1.imprimirFactura();        
        System.out.println("\n------------------------------------------");
        
        // Registramos la venta de una Moto usando el mismo proceso
        Venta factura2 = new Venta(vendedor, comprador, moto1);
        factura2.imprimirFactura();
        
    }
```