# Prepare a chain integration

This guide shows how to prepare a read-only connection to the Autheo chain. It is not a tested mainnet transaction tutorial.

## Gather the contract first

1. Select the supported release and record its source revision.
2. Get an endpoint from an authorized operator. Find out which interface it serves: Cosmos REST, gRPC, CometBFT RPC or Ethereum JSON-RPC. They are different interfaces.
3. Confirm the network identity with that interface's supported method. Compare it with the approved network configuration.
4. Confirm authentication, request limits, CORS policy, supported methods and retention requirements with the operator.
5. Start with a read-only request. While you debug connectivity, do not sign, broadcast, bridge or approve token spending.

## A source-defined REST query

The reviewed protobuf (the chain's interface definition) declares a GET mapping for the AUTHEO module parameters:

~~~sh
# Set this only to a Cosmos REST base URL confirmed by your operator.
export AUTHEO_REST_URL='https://your-approved-rest-host.example'
curl --fail-with-body --silent --show-error \
  "${AUTHEO_REST_URL%/}/autheo/v1/params"
~~~

Replace the example host. This command is illustrative and **was not run against a live AUTHEO endpoint**. A 404 can mean the wrong API family, a disabled gateway or a release mismatch. It does not mean the chain is absent. The [API reference](../reference/api.md) identifies the source mapping.

## Before transaction support

Add each of these, based on the selected release:

- an explicit network check
- fee estimation
- account sequence handling
- signing isolation
- user confirmation
- broadcast response handling
- final outcome verification

A UI acknowledgement is not settlement. Test failures, retries, duplicate submissions and cancellation in an approved non-production environment.

Use [troubleshooting](../troubleshooting/index.md) to report failures safely.
