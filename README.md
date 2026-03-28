# NestedMapping.sol
Remix - Deploy Contract On Base Network NestedMapping.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract NestedMapping {
    mapping(address => mapping(uint => bool)) public data;

    function set(uint key, bool value) public {
        data[msg.sender][key] = value;
    }
}
