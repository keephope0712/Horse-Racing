# Horse-Racing
Horse Racing
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract BaseHorseRacing {
    address public owner;
    
    uint256 public totalRaces;
    mapping(uint256 => Race) public races;
    
    struct Race {
        uint256 raceId;
        uint256 timestamp;
        uint8 winningHorse;
        mapping(address => uint8) playerChoice;
        mapping(address => bool) hasPlayed;
    }
    
    mapping(address => uint256) public playerWins;
    mapping(address => uint256) public playerPoints;
    mapping(address => uint256) public playerTotalRaces;
    
    event RaceCreated(uint256 raceId, uint256 timestamp);
    event RaceResult(uint256 raceId, uint8 winningHorse);
    event PlayerRaced(address player, uint256 raceId, uint8 chosenHorse);
    
    constructor() {
        owner = msg.sender;
    }
    
    // ==================== Play the Game (Free) ====================
    function enterRace(uint8 _horse) external {
        require(_horse >= 1 && _horse <= 8, "Horse number must be 1-8");
        
        totalRaces++;
        uint256 raceId = totalRaces;
        
        Race storage race = races[raceId];
        race.raceId = raceId;
        race.timestamp = block.timestamp;
        
        // Determine winner using on-chain randomness
        bytes32 randomHash = keccak256(abi.encodePacked(
            blockhash(block.number - 1),
            msg.sender,
            block.timestamp,
            totalRaces
        ));
        
        uint8 winner = (uint8(uint256(randomHash) % 8)) + 1;
        race.winningHorse = winner;
        
        race.playerChoice[msg.sender] = _horse;
        race.hasPlayed[msg.sender] = true;
        
        playerTotalRaces[msg.sender]++;
        
        if (_horse == winner) {
            playerWins[msg.sender]++;
            playerPoints[msg.sender] += 100;   // 100 points per win
        } else {
            playerPoints[msg.sender] += 10;    // 10 points for participation
        }
        
        emit RaceCreated(raceId, block.timestamp);
        emit RaceResult(raceId, winner);
        emit PlayerRaced(msg.sender, raceId, _horse);
    }
    
    // ==================== View Functions ====================
    function getRace(uint256 _raceId) external view returns (
        uint256 raceId,
        uint256 timestamp,
        uint8 winningHorse
    ) {
        Race storage race = races[_raceId];
        return (race.raceId, race.timestamp, race.winningHorse);
    }
    
    function getPlayerStats(address _player) external view returns (
        uint256 wins,
        uint256 points,
        uint256 totalRacesPlayed
    ) {
        return (playerWins[_player], playerPoints[_player], playerTotalRaces[_player]);
    }
    
    function hasPlayedCurrentRace(address _player) external view returns (bool) {
        return races[totalRaces].hasPlayed[_player];
    }
    
    // ==================== Admin ====================
    function transferOwnership(address newOwner) external onlyOwner {
        require(newOwner != address(0), "Invalid owner");
        owner = newOwner;
    }
    
    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }
}
0x3c7949903e504d92c7dea2629b252d726ecfdebae0fd3c44d3d3d8a8456770a0
