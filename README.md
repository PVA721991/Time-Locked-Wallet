# Time-Locked-Wallet
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract TimeLockedWallet {
    address public owner;
    uint256 public unlockTime;

    constructor(uint256 _daysUntilUnlock) payable {
        owner = msg.sender;
        unlockTime = block.timestamp + (_daysUntilUnlock * 1 days);
    }

    function withdraw() public {
        require(msg.sender == owner, "Not owner");
        require(block.timestamp >= unlockTime, "Still locked");
        payable(owner).transfer(address(this).balance);
    }

    function getLockedAmount() public view returns (uint256) {
        return address(this).balance;
    }
}
