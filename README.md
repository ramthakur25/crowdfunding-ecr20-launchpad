// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

contract CrowdFunding {

    struct Campaign {
        address payable creator;
        string title;
        string description;
        uint goal;
        uint deadline;
        uint amountRaised;
        bool goalReached;
    }

    mapping(uint => Campaign) public campaigns;
    mapping(uint => mapping(address => uint)) public contributions;

    uint public campaignCount;

    // 1️⃣ Create a new campaign
    function createCampaign(
        string memory _title,
        string memory _description,
        uint _goal,
        uint _durationInDays
    ) public {
        campaignCount++;
        campaigns[campaignCount] = Campaign(
            payable(msg.sender),
            _title,
            _description,
            _goal,
            block.timestamp + (_durationInDays * 1 days),
            0,
            false
        );
    }

    // 2️⃣ Contribute to campaign
    function contribute(uint _campaignId) public payable {
        Campaign storage camp = campaigns[_campaignId];
        require(block.timestamp < camp.deadline, "Campaign ended");

        camp.amountRaised += msg.value;
        contributions[_campaignId][msg.sender] += msg.value;

        if (camp.amountRaised >= camp.goal) {
            camp.goalReached = true;
        }
    }

    // 3️⃣ Withdraw funds (only if goal is reached)
    function withdraw(uint _campaignId) public {
        Campaign storage camp = campaigns[_campaignId];
        require(msg.sender == camp.creator, "Only creator can withdraw");
        require(camp.goalReached, "Funding goal not reached");

        uint amount = camp.amountRaised;
        camp.amountRaised = 0;
        camp.creator.transfer(amount);
    }

    // 4️⃣ Refund if campaign failed
    function refund(uint _campaignId) public {
        Campaign storage camp = campaigns[_campaignId];
        require(block.timestamp > camp.deadline, "Campaign not ended");
        require(!camp.goalReached, "Goal reached, no refunds");

        uint contributedAmount = contributions[_campaignId][msg.sender];
        require(contributedAmount > 0, "No contribution");

        contributions[_campaignId][msg.sender] = 0;
        payable(msg.sender).transfer(contributedAmount);
    }
}
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

contract CrowdFunding {

    struct Campaign {
        address payable creator;
        string title;
        string description;
        uint goal;
        uint deadline;
        uint amountRaised;
        bool goalReached;
    }

    mapping(uint => Campaign) public campaigns;
    mapping(uint => mapping(address => uint)) public contributions;

    uint public campaignCount;

    // 1️⃣ Create a new campaign
    function createCampaign(
        string memory _title,
        string memory _description,
        uint _goal,
        uint _durationInDays
    ) public {
        campaignCount++;
        campaigns[campaignCount] = Campaign(
            payable(msg.sender),
            _title,
            _description,
            _goal,
            block.timestamp + (_durationInDays * 1 days),
            0,
            false
        );
    }

    // 2️⃣ Contribute to campaign
    function contribute(uint _campaignId) public payable {
        Campaign storage camp = campaigns[_campaignId];
        require(block.timestamp < camp.deadline, "Campaign ended");

        camp.amountRaised += msg.value;
        contributions[_campaignId][msg.sender] += msg.value;

        if (camp.amountRaised >= camp.goal) {
            camp.goalReached = true;
        }
    }

    // 3️⃣ Withdraw funds (only if goal is reached)
    function withdraw(uint _campaignId) public {
        Campaign storage camp = campaigns[_campaignId];
        require(msg.sender == camp.creator, "Only creator can withdraw");
        require(camp.goalReached, "Funding goal not reached");

        uint amount = camp.amountRaised;
        camp.amountRaised = 0;
        camp.creator.transfer(amount);
    }

    // 4️⃣ Refund if campaign failed
    function refund(uint _campaignId) public {
        Campaign storage camp = campaigns[_campaignId];
        require(block.timestamp > camp.deadline, "Campaign not ended");
        require(!camp.goalReached, "Goal reached, no refunds");

        uint contributedAmount = contributions[_campaignId][msg.sender];
        require(contributedAmount > 0, "No contribution");

        contributions[_campaignId][msg.sender] = 0;
        payable(msg.sender).transfer(contributedAmount);
    }
}
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

contract CrowdFunding {

    struct Campaign {
        address payable creator;
        string title;
        string description;
        uint goal;
        uint deadline;
        uint amountRaised;
        bool goalReached;
    }

    mapping(uint => Campaign) public campaigns;
    mapping(uint => mapping(address => uint)) public contributions;

    uint public campaignCount;

    // 1️⃣ Create a new campaign
    function createCampaign(
        string memory _title,
        string memory _description,
        uint _goal,
        uint _durationInDays
    ) public {
        campaignCount++;
        campaigns[campaignCount] = Campaign(
            payable(msg.sender),
            _title,
            _description,
            _goal,
            block.timestamp + (_durationInDays * 1 days),
            0,
            false
        );
    }

    // 2️⃣ Contribute to campaign
    function contribute(uint _campaignId) public payable {
        Campaign storage camp = campaigns[_campaignId];
        require(block.timestamp < camp.deadline, "Campaign ended");

        camp.amountRaised += msg.value;
        contributions[_campaignId][msg.sender] += msg.value;

        if (camp.amountRaised >= camp.goal) {
            camp.goalReached = true;
        }
    }

    // 3️⃣ Withdraw funds (only if goal is reached)
    function withdraw(uint _campaignId) public {
        Campaign storage camp = campaigns[_campaignId];
        require(msg.sender == camp.creator, "Only creator can withdraw");
        require(camp.goalReached, "Funding goal not reached");

        uint amount = camp.amountRaised;
        camp.amountRaised = 0;
        camp.creator.transfer(amount);
    }

    // 4️⃣ Refund if campaign failed
    function refund(uint _campaignId) public {
        Campaign storage camp = campaigns[_campaignId];
        require(block.timestamp > camp.deadline, "Campaign not ended");
        require(!camp.goalReached, "Goal reached, no refunds");

        uint contributedAmount = contributions[_campaignId][msg.sender];
        require(contributedAmount > 0, "No contribution");

        contributions[_campaignId][msg.sender] = 0;
        payable(msg.sender).transfer(contributedAmount);
    }
}
0xd427744F905C8054c75d7F7953A7F1869DF8c54B
<img width="1920" height="1032" alt="Address _ Core Testnet2 Scan - Google Chrome 11_20_2025 2_37_48 AM" src="https://github.com/user-attachments/assets/8a26c269-8075-4138-aad1-7822a2ffb16c" />

