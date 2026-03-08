# ZeroWaste

The project integrates two key concepts: food waste management and personalized recipe generation based on user preferences.

The primary goal is to reduce food waste by helping users utilize ingredients before they expire. Instead of offering generic or repetitive recipes, the system suggests customized recipes tailored to each user’s unique taste profile.

For instance, if a user has several food items nearing expiration, the application will provide personalized recipe recommendations that creatively use those ingredients ensuring the meals are both enjoyable and waste-free.

## Main Features

* Login/signup page: This is where we will authorize users before they can access the feature of the application, also if users account do not exist then do a sign up.

* Dashboard page: This shows how many food items we have, how many items are nearing their expiry date, and which food items are running low in stock.

* Food Inventory Page: This is where the data stored on food items that has been bought by customer is shown in a table format where we will store food name, food count/weight, food expiration date.

* Recipe Recommendation Page: Based upon the user's preference we will suggest recipes to the user so they make their favourite cuisine by using those food items which will expire soon/in inventory in near future.

* User Preference Page: This is where the user inputs their dietary preferences, allergies, preferred cuisine type and desired calorie range (min/max).

## Class Diagram

```mermaid

classDiagram
    direction TB

    class MainRunner {
        +start(Stage)
        +stop()
        +main(String[])
    }

    class BaseEntity {
        <<abstract>>
        - int id
        +getId() int
    }

    class User {
        - String email
        - String password
        - String userName
        - String firstName
        - String lastName
        - HashSet~String~ cuisines
        - HashSet~String~ diets
        - HashSet~String~ allergies
        - int maxCalories
        - int minCalories
        - Pantry pantry
        +validateLogin(String) boolean
        +isProfileCompleted() boolean
        +getPantry() Pantry
        +getFullName() String
    }

    class Pantry {
        - List~FoodItem~ inventory
        - User owner
        - Set~String~ shoppingList
        +addItem(FoodItem)
        +removeItem(FoodItem)
        +updateItem(FoodItem)
        +getAllItems() List~FoodItem~
        +getExpiredItems() List~FoodItem~
        +getExpiringWithinDays(int) List~FoodItem~
        +getLowStockItems() List~FoodItem~
    }

    class FoodItem {
        - String foodName
        - String category
        - MeasurementType measurementType
        - double quantity
        - int count
        - LocalDate expireDate
        - LocalDate purchaseDate
        +isExpired() boolean
        +getDaysUntilExpiration() long
        +getQuantityDisplay() String
    }

    class MeasurementType {
        <<enumeration>>
        GALLON
        OUNCE
        COUNT
    }

    class BaseController {
        # static User currentUser
        +showSuccessAlert(String)
        +showErrorAlert(String)
        +navigateToPage(String, User, String)
        +getCurrentStage(Node) Stage
        +setCurrentUser(User)
        +getCurrentUser() User
        +clearSession()
        +isUserLoggedIn() boolean
    }

    class LoginController {
        - TextField loginUsername
        - PasswordField loginPassword
        - Button loginBtn
        - TextField signupFirstName
        - TextField signupLastName
        - TextField signupEmail
        - TextField signupUsername
        - PasswordField signupPassword
        - Button signupBtn
        - static List~User~ registeredUsers
        +initialize(URL, ResourceBundle)
        +handleLogin()
        +handleSignUp()
        +addUser(User)
    }

    class DashboardController {
        +initialize(URL, ResourceBundle)
        +refreshDashboard()
        +handleInventoryNavigation()
        +handleRecipeNavigation()
        +handlePreferencesNavigation()
        +handleLogout()
    }

    class InventoryController {
        +initialize(URL, ResourceBundle)
        +handleAddItem()
        +handleUpdateItem()
        +handleRemoveItem()
        +handleClearForm()
        +refreshInventoryTable()
    }

    class PreferencesController {
        +initialize(URL, ResourceBundle)
        +savePreferences()
        +populateExistingPreferences()
    }

    class RecipeController {
        +initialize(URL, ResourceBundle)
        +searchRecipes()
        +displayRecipes()
    }

    %% Inheritance (domain)
    BaseEntity <|-- User
    BaseEntity <|-- FoodItem

    %% Aggregation / composition
    User "1" o-- "1" Pantry : pantry
    Pantry "1" o-- "*" FoodItem : inventory
    MeasurementType <.. FoodItem : uses

    %% Controllers hierarchy
    BaseController <|-- LoginController
    BaseController <|-- DashboardController
    BaseController <|-- InventoryController
    BaseController <|-- PreferencesController
    BaseController <|-- RecipeController

    %% Session relationship
    User <-- BaseController : currentUser (session)

    %% App entry
    MainRunner ..> LoginController : loads login.fxml

```

**Domain-only class diagram**

```mermaid

classDiagram
    direction LR

    class User {
        - String email
        - String password
        - String userName
        - String firstName
        - String lastName
        - HashSet~String~ cuisines
        - HashSet~String~ diets
        - HashSet~String~ allergies
        - int maxCalories
        - int minCalories
        +getFullName() String
    }

    class Pantry {
        - List~FoodItem~ inventory
        +addItem(FoodItem)
        +removeItem(FoodItem)
        +updateItem(FoodItem)
        +getExpiredItems() List~FoodItem~
    }

    class FoodItem {
        - String foodName
        - String category
        - MeasurementType measurementType
        - double quantity
        - int count
        - LocalDate expireDate
        +isExpired() boolean
    }

    class MeasurementType {
        <<enumeration>>
        GALLON
        OUNCE
        COUNT
    }

    %% Relationships
    User "1" o-- "1" Pantry : owns
    Pantry "1" o-- "*" FoodItem : contains
    MeasurementType <.. FoodItem : uses


```

**MVC Model**

```mermaid

flowchart TB

%% ===== PRESENTATION LAYER (TOP) =====
subgraph presentation_layer["Presentation Layer - FXML Views"]
direction TB
    loginFXML["login.fxml\n- Authentication\n- User registration\n- Form validation"]
    dashboardFXML["dashboard.fxml\n- Statistics overview\n- Navigation center\n- Real-time updates\n- 42 items, 5 expiring"]
    inventoryFXML["inventory.fxml\n- TableView + CRUD"]
    recipesFXML["recipes.fxml\n- Spoonacular search\n- Recipe cards\n- Expiring priority\n- 150 calls per day"]
    prefsFXML["user-preferences.fxml\n- Dietary requirements\n- Allergy management\n- Cuisine preferences\n- Save or Reset"]
end

%% ===== CONTROLLERS (MIDDLE LAYER) =====
subgraph controllers_layer["Controllers Layer"]
direction TB
    BaseController["BaseController (abstract)\n- static currentUser\n- showAlert()\n- navigateToPage()\n- Session management"]
    LoginController["LoginController\n- handleLogin()\n- handleSignUp()\nextends Base"]
    DashboardController["DashboardController\n- loadDashboardStats()\n- setUserGreeting()\nextends Base"]
    InventoryController["InventoryController\n- handleAddItem()\n- applyTableStyling()\nextends Base"]
    RecipeController["RecipeController\n- searchRecipes()\n- callSpoonacular()\nextends Base"]
    PrefsController["PreferencesController\n- savePreferences()\n- resetPreferences()\nextends Base"]
end

%% ===== MODEL LAYER (BOTTOM) =====
subgraph model_layer["Model Layer"]
direction TB
    BaseEntity["BaseEntity (abstract)\n- id generation\n- counter = 1000"]
    UserModel["User\n- authentication\n- preferences\nextends BaseEntity"]
    PantryModel["Pantry\n- List FoodItem\n- Set shopping\niterable"]
    FoodItemModel["FoodItem\n- expiry tracking\n- quantity or count\nextends BaseEntity"]
    MeasurementEnum["MeasurementType (enum)\n- GALLON\n- OUNCE\n- COUNT"]
    MainRunner["MainRunner\n- start()\n- main()"]
end

%% ===== WIRES BETWEEN LAYERS =====

%% Views → Controllers (vertical arrows)
loginFXML --> LoginController
dashboardFXML --> DashboardController
inventoryFXML --> InventoryController
recipesFXML --> RecipeController
prefsFXML --> PrefsController

%% Controllers inherit BaseController
LoginController --> BaseController
DashboardController --> BaseController
InventoryController --> BaseController
RecipeController --> BaseController
PrefsController --> BaseController

%% Controllers → Model
LoginController --> UserModel
DashboardController --> PantryModel
InventoryController --> FoodItemModel
RecipeController --> FoodItemModel
PrefsController --> UserModel

%% Model internal relationships
PantryModel --> FoodItemModel
UserModel --> MeasurementEnum
MainRunner --> LoginController


```