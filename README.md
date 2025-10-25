// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

// Контракт для хранения и управления средствами
contract ArbitrumSimpleWallet {
    address public owner; // Владелец контракта
    mapping(address => uint256) public balances; // Баланс пользователей

    // События для логирования
    event Deposited(address indexed user, uint256 amount);
    event Withdrawn(address indexed user, uint256 amount);

    // Модификатор для проверки владельца
    modifier onlyOwner() {
        require(msg.sender == owner, "Only owner can call this function");
        _;
    }

    // Конструктор, устанавливающий владельца контракта
    constructor() {
        owner = msg.sender;
    }

    // Функция для внесения средств
    function deposit() public payable {
        require(msg.value > 0, "Deposit amount must be greater than 0");
        balances[msg.sender] += msg.value;
        emit Deposited(msg.sender, msg.value);
    }

    // Функция для вывода средств
    function withdraw(uint256 amount) public {
        require(balances[msg.sender] >= amount, "Insufficient balance");
        balances[msg.sender] -= amount;
        payable(msg.sender).transfer(amount);
        emit Withdrawn(msg.sender, amount);
    }

    // Функция для проверки баланса контракта (только владелец)
    function getContractBalance() public view onlyOwner returns (uint256) {
        return address(this).balance;
    }

    // Функция для получения баланса пользователя
    function getUserBalance(address user) public view returns (uint256) {
        return balances[user];
    }
}
