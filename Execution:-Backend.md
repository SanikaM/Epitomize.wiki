# Run Frontend Server
In the project directory, you can run:

    npm start

Runs the backend server in the development mode.
Open http://localhost:8081 to view it in your browser or postman.

### To Start Backend Server (Mac OS system)

    cd epitomise-backend/
    cd database/migrate
    go run autoMigrate.go 
    cd ..
    cd ..
    go run main.go

Launches the backend server in a single terminal so that all APIs can be executed. 
### Unit Tests (Using Golang Test Library)

To run the unit tests, we run the following command -

    go test -v