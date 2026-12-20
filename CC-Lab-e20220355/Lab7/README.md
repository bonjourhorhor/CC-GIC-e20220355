# Cloud Lab 7 Submission — API Gateway and DynamoDB

Copy this template to `cc-lab-YOUR_ID/lab7/README.md` in your own repository. Follow [the instructions](lab7-instruction.md). Put your screenshots in `lab7/images/` and your three scripts in `lab7/`.

- **Student name: Luy Lyhor**
- **Student ID: e20220355**
- **Learner Lab user name:LUY_LYHOR_2**
- **Date completed: 20/12/2026**

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. DynamoDB identifies an item by its **whole primary key**, not by the partition key alone. My `Fruits` table uses a composite primary key: partition key `Name` + sort key `Color`. `Apple / Red` and `Apple / Green` have the same partition key (`Apple`) but different sort keys (`Red`, `Green`), so their primary keys are different and DynamoDB stores them as two separate items in the same partition, sorted by `Color`.

2. API Gateway calls DynamoDB through the DynamoDB **HTTP API**. In that API every action (`GetItem`, `PutItem`, `Query`, …) is sent as an HTTP **POST** request, with a JSON body that says which table and key to use. So the client's `GET /fruit/{name}` is translated by the integration into a `POST` to DynamoDB with the action `GetItem`. The method the client uses and the method API Gateway uses to call the backend are independent.

3. A mapping template converts the request the API receives into the format the backend expects (here, a DynamoDB `GetItem` request body). In my GET template:
   - `"TableName": "Fruits"` is fixed text written in the template.
   - `"Name": {"S": "$input.params('name')"}` comes from the `{name}` **path parameter**, e.g. `Apple` in `/fruit/Apple`.
   - `"Color": {"S": "$input.params('color')"}` comes from the `color` **query string parameter**, e.g. `?color=Red`.
   - `"S"` tells DynamoDB the value is a String.

4. The API still answered with **HTTP 200**, but the body was an error from DynamoDB: `ValidationException – The AttributeValue for a key attribute cannot contain an empty string value. Key: Color`. Without `color`, `$input.params('color')` is empty, so the template sends an empty sort key. `GetItem` needs the **full primary key** (`Name` and `Color`), so DynamoDB refused the request. API Gateway did not block it first, because the method has no request validator enabled, so the "required" `color` parameter was not checked.

5. **Advantage:** there is no server or Lambda code to write, deploy, manage or pay for. API Gateway talks straight to DynamoDB, so the API is simpler, cheaper and has lower latency.
   **Limit:** the API can only do what a mapping template can express. There is no real business logic, input checking or combining of several actions, and DynamoDB errors come back as they are (e.g. HTTP 200 with an error body), so error handling is limited.

## Problems and how I solved them (optional)

- Calling `GET /fruit/Apple` without `color` returned HTTP 200 with a `ValidationException` instead of a clear error. I found it by testing the URL with `curl`, and solved it by always sending the `color` query parameter (as `get_fruit.py` does). Enabling a request validator on the GET method would make API Gateway reject the request with HTTP 400 instead.

## AI note (optional)

I used an AI assistant (Claude) to help me with this lab: it helped set up the table and the API, run the scripts and explain the results. One suggestion it gave was to test `GET /fruit/Apple` without the `color` parameter to see what happens. I checked it by running the request with `curl` in CloudShell and reading the response: DynamoDB returned a `ValidationException` because the `Color` key was empty, which matched the explanation.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.