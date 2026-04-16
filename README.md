# CheckRange.sol
CheckRange.sol
pragma solidity ^0.8.20;
contract CheckRange {
    function check(uint x) public pure returns(bool){
        return x >= 10 && x <= 100;
    }
}
