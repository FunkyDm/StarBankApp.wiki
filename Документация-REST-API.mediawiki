openapi: 3.0.1
servers:
- url: http://localhost:8080
  description: Generated server url
paths:
  /rule:
    get:
      tags:
      - dynamic-rule-controller
      operationId: getAllRules
      responses:
        "200":
          description: OK
          content:
            '*/*':
              schema:
                type: object
                additionalProperties:
                  type: array
                  items:
                    $ref: "#/components/schemas/DynamicRuleDTO"
    post:
      tags:
      - dynamic-rule-controller
      operationId: createRule
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/DynamicRuleDTO"
        required: true
      responses:
        "200":
          description: OK
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/DynamicRuleDTO"
  /management/clear-caches:
    post:
      tags:
      - rule-stat-controller
      operationId: clearCaches
      responses:
        "200":
          description: OK
  /rule/stats:
    get:
      tags:
      - dynamic-rule-controller
      operationId: getStats
      responses:
        "200":
          description: OK
          content:
            '*/*':
              schema:
                type: object
                additionalProperties:
                  type: array
                  items:
                    $ref: "#/components/schemas/RuleStatDTO"
  /recommendation/{userId}:
    get:
      tags:
      - recommendation-controller
      operationId: getRecommendations
      parameters:
      - name: userId
        in: path
        required: true
        schema:
          type: string
          format: uuid
      responses:
        "200":
          description: OK
          content:
            '*/*':
              schema:
                type: array
                items:
                  $ref: "#/components/schemas/Recommendation"
  /management/info:
    get:
      tags:
      - info-controller
      operationId: info
      responses:
        "200":
          description: OK
          content:
            '*/*':
              schema:
                type: object
                additionalProperties:
                  type: string
  /rule/{id}:
    delete:
      tags:
      - dynamic-rule-controller
      operationId: deleteRule
      parameters:
      - name: id
        in: path
        required: true
        schema:
          type: string
          format: uuid
      responses:
        "200":
          description: OK
components:
  schemas:
    DynamicRuleDTO:
      type: object
      properties:
        product_name:
          type: string
        product_id:
          type: string
          format: uuid
        product_text:
          type: string
        rule:
          uniqueItems: true
          type: array
          items:
            $ref: "#/components/schemas/QueryDTO"
    QueryDTO:
      type: object
      properties:
        query:
          type: string
        arguments:
          type: array
          items:
            type: string
        negate:
          type: boolean
    RuleStatDTO:
      type: object
      properties:
        ruleId:
          type: string
          format: uuid
        count:
          type: integer
          format: int32
    Recommendation:
      type: object
      properties:
        name:
          type: string
        id:
          type: string
          format: uuid
        text:
          type: string
