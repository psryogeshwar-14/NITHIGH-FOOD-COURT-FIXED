# NitHigh Bites 🍔🍕🥤

Welcome to **NitHigh Bites**, a premium campus food-ordering web application built with a Java Spring Boot backend, H2 database, and a modern frontend interface.

This repository contains the fully debugged, optimized, and verified version of the application, resolving all compilation errors, JPA mappings, component wiring issues, database deferred loading, REST API designs, validation constraints, and unit/integration tests.

---

## 🚀 How to Run the Application

### 1. Prerequisites
- **Java JDK 17 or 21** installed and configured.
- **Apache Maven** installed.

### 2. Start the Backend Server
Navigate to the `backend` directory and run the Spring Boot application:
```bash
cd backend
mvn spring-boot:run
```
The server will boot up and start listening on **port 8080** (http://localhost:8080).
- **H2 Console**: Accessible at `http://localhost:8080/h2-console`
  - **JDBC URL**: `jdbc:h2:mem:nithighbites`
  - **Username**: `sa`
  - **Password**: *(leave blank)*

### 3. Run the Frontend
The frontend is a vanilla Web application featuring a modern glassmorphic dark theme:
1. Navigate to the `frontend/` directory.
2. Open [index.html](file:///c:/Users/psryo/OneDrive/Documents/Reverse%20Debugging%20event/frontend/index.html) directly in any web browser.
3. Click **"Check Backend"** or refresh the page to verify connection status (should show green health: *"NitHigh Bites backend is running"*).

---

## 🧪 Testing

To run the complete suite of **26 unit, integration, and nightmare validation tests**, run the following command from the `backend/` directory:
```bash
mvn test
```
All tests pass cleanly with `BUILD SUCCESS` and zero errors or failures.

---

## 🛠️ Summary of Fixes Implemented

### 1. Backend Core & Configuration
- **JPA Constructors**: Added default no-argument constructors to the `FoodItem` and `FoodOrder` entities to support Hibernate initialization.
- **Repository Methods**: Fixed query method naming typo in `FoodItemRepository` from `findByNamesContaining` to `findByNameContaining`.
- **Spring Bean Scanner**: Uncommented `@Service` annotation in `FoodService` to enable proper component scanning and dependency injection.
- **H2 Data Seeding**: Enabled `spring.jpa.defer-datasource-initialization=true` in `application.properties` to ensure H2 schema creation completes before `data.sql` runs.

### 2. REST API & Exception Handling
- **Endpoints Standard**: Corrected endpoints in `FoodController` to plural REST naming conventions (`/foods`, `/foods/search`, `/orders`).
- **Parameter Name Erasure**: Declared explicit names in `@RequestParam(name = "...")` to prevent parameter mapping failure when compiler reflection parameters are disabled.
- **Validation**: Implemented strict validation checks for food item prices, names, order quantities, and total values.
- **Global Error Handling**: Created a custom `@RestControllerAdvice` in `GlobalExceptionHandler` to catch bad validations and cleanly return HTTP 400 Bad Request status.

### 3. Frontend Upgrades
- **Backend Port**: Corrected backend connection port from `3000` to `8080`.
- **Object Mapping Sync**: Standardized frontend fields (e.g. `imageUrl`, `customerName`, `totalPrice`) to match the exact JSON properties serialized by JPA entities.
- **Visual Design**: Restyled the UI with a modern dark theme, smooth gradient buttons, responsive grids, checkout card sections, and micro-interactions.

### 4. Test Harness Correction
- Corrected unit test configurations, replaced deprecated Mockito annotations, corrected math test expectations, and restored static assertions in `FoodNightmareBrokenTest`, `FoodControllerTest`, and `FoodServiceTest`.
