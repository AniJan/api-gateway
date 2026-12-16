# api-gateway

Spring Cloud Gateway on port 8090: routes `/api/v1/**` to the services and rejects requests without a valid
Keycloak token at the edge. Services re-validate tokens themselves (zero trust).
