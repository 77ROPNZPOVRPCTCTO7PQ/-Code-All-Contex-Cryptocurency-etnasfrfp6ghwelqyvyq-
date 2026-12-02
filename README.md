pragma solidity ^0.4.17;
/**
 * @title SafeMath
 * @dev Math operations with safety checks that throw on error
 */
library SafeMath {
    function mul(uint256 a, uint256 b) internal pure returns (uint256) {
        if (a == 0) {
            return 0;
        }
        uint256 c = a * b;
        assert(c / a == b);
        return c;
    }
    function div(uint256 a, uint256 b) internal pure returns (uint256) {
        // assert(b > 0); // Solidity automatically throws when dividing by 0
        uint256 c = a / b;
        // assert(a == b * c + a % b); // There is no case in which this doesn't hold
        return c;
    }
    function sub(uint256 a, uint256 b) internal pure returns (uint256) {
        assert(b <= a);
        return a - b;
    }
    function add(uint256 a, uint256 b) internal pure returns (uint256) {
        uint256 c = a + b;
        assert(c >= a);
        return c;
    }
}
/**
 * @title Ownable
 * @dev The Ownable contract has an owner address, and provides basic authorization control
 * functions, this simplifies the implementation of "user permissions".
 */
contract Ownable {
    address public owner;
    /**
      * @dev The Ownable constructor sets the original `owner` of the contract to the sender
      * account.
      */
    function Ownable() public {
        owner = msg.sender;
    }
    /**
      * @dev Throws if called by any account other than the owner.
      */
    modifier onlyOwner() {
        require(msg.sender == owner);
        _;
    }
    /**
    * @dev Allows the current owner to transfer control of the contract to a newOwner.
    * @param newOwner The address to transfer ownership to.
    */
    function transferOwnership(address newOwner) public onlyOwner {
        if (newOwner != address(0)) {
            owner = newOwner;
        }
    }
}
/**
 * @title ERC20Basic
 * @dev Simpler version of ERC20 interface
 * @dev see https://github.com/ethereum/EIPs/issues/20
 */
contract ERC20Basic {
    uint public _totalSupply;
    function totalSupply() public constant returns (uint);
    function balanceOf(address who) public constant returns (uint);
    function transfer(address to, uint value) public;
    event Transfer(address indexed from, address indexed to, uint value);
}
/**
 * @title ERC20 interface
 * @dev see https://github.com/ethereum/EIPs/issues/20
 */
contract ERC20 is ERC20Basic {
    function allowance(address owner, address spender) public constant returns (uint);
    function transferFrom(address from, address to, uint value) public;
    function approve(address spender, uint value) public;
    event Approval(address indexed owner, address indexed spender, uint value);
}
/**
 * @title Basic token
 * @dev Basic version of StandardToken, with no allowances.
 */
contract BasicToken is Ownable, ERC20Basic {
    using SafeMath for uint;
    mapping(address => uint) public balances;
    // additional variables for use if transaction fees ever became necessary
    uint public basisPointsRate = 0;
    uint public maximumFee = 0;
    /**
    * @dev Fix for the ERC20 short address attack.
    */
    modifier onlyPayloadSize(uint size) {
        require(!(msg.data.length < size + 4));
        _;
    }
    /**
    * @dev transfer token for a specified address
    * @param _to The address to transfer to.
    * @param _value The amount to be transferred.
    */
    function transfer(address _to, uint _value) public onlyPayloadSize(2 * 32) {
        uint fee = (_value.mul(basisPointsRate)).div(10000);
        if (fee > maximumFee) {
            fee = maximumFee;
        }
        uint sendAmount = _value.sub(fee);
        balances[msg.sender] = balances[msg.sender].sub(_value);
        balances[_to] = balances[_to].add(sendAmount);
        if (fee > 0) {
            balances[owner] = balances[owner].add(fee);
            Transfer(msg.sender, owner, fee);
        }
        Transfer(msg.sender, _to, sendAmount);
    }
    /**
    * @dev Gets the balance of the specified address.
    * @param _owner The address to query the the balance of.
    * @return An uint representing the amount owned by the passed address.
    */
    function balanceOf(address _owner) public constant returns (uint balance) {
        return balances[_owner];
    }
}
/**
 * @title Standard ERC20 token
 *
 * @dev Implementation of the basic standard token.
 * @dev https://github.com/ethereum/EIPs/issues/20
 * @dev Based oncode by FirstBlood: https://github.com/Firstbloodio/token/blob/master/smart_contract/FirstBloodToken.sol
 */
contract StandardToken is BasicToken, ERC20 {
    mapping (address => mapping (address => uint)) public allowed;
    uint public constant MAX_UINT = 2**256 - 1;
    /**
    * @dev Transfer tokens from one address to another
    * @param _from address The address which you want to send tokens from
    * @param _to address The address which you want to transfer to
    * @param _value uint the amount of tokens to be transferred
    */
    function transferFrom(address _from, address _to, uint _value) public onlyPayloadSize(3 * 32) {
        var _allowance = allowed[_from][msg.sender];
        // Check is not needed because sub(_allowance, _value) will already throw if this condition is not met
        // if (_value > _allowance) throw;
        uint fee = (_value.mul(basisPointsRate)).div(10000);
        if (fee > maximumFee) {
            fee = maximumFee;
        }
        if (_allowance < MAX_UINT) {
            allowed[_from][msg.sender] = _allowance.sub(_value);
        }
        uint sendAmount = _value.sub(fee);
        balances[_from] = balances[_from].sub(_value);
        balances[_to] = balances[_to].add(sendAmount);
        if (fee > 0) {
            balances[owner] = balances[owner].add(fee);
            Transfer(_from, owner, fee);
        }
        Transfer(_from, _to, sendAmount);
    }
    /**
    * @dev Approve the passed address to spend the specified amount of tokens on behalf of msg.sender.
    * @param _spender The address which will spend the funds.
    * @param _value The amount of tokens to be spent.
    */
    function approve(address _spender, uint _value) public onlyPayloadSize(2 * 32) {
        // To change the approve amount you first have to reduce the addresses`
        //  allowance to zero by calling `approve(_spender, 0)` if it is not
        //  already 0 to mitigate the race condition described here:
        //  https://github.com/ethereum/EIPs/issues/20#issuecomment-263524729
        require(!((_value != 0) && (allowed[msg.sender][_spender] != 0)));
        allowed[msg.sender][_spender] = _value;
        Approval(msg.sender, _spender, _value);
    }
    /**
    * @dev Function to check the amount of tokens than an owner allowed to a spender.
    * @param _owner address The address which owns the funds.
    * @param _spender address The address which will spend the funds.
    * @return A uint specifying the amount of tokens still available for the spender.
    */
    function allowance(address _owner, address _spender) public constant returns (uint remaining) {
        return allowed[_owner][_spender];
    }
}
/**
 * @title Pausable
 * @dev Base contract which allows children to implement an emergency stop mechanism.
 */
contract Pausable is Ownable {
  event Pause();
  event Unpause();
  bool public paused = false;
  /**
   * @dev Modifier to make a function callable only when the contract is not paused.
   */
  modifier whenNotPaused() {
    require(!paused);
    _;
  }
  /**
   * @dev Modifier to make a function callable only when the contract is paused.
   */
  modifier whenPaused() {
    require(paused);
    _;
  }
  /**
   * @dev called by the owner to pause, triggers stopped state
   */
  function pause() onlyOwner whenNotPaused public {
    paused = true;
    Pause();
  }
  /**
   * @dev called by the owner to unpause, returns to normal state
   */
  function unpause() onlyOwner whenPaused public {
    paused = false;
    Unpause();
  }
}
contract BlackList is Ownable, BasicToken {
    /////// Getters to allow the same blacklist to be used also by other contracts (including upgraded Tether) ///////
    function getBlackListStatus(address _maker) external constant returns (bool) {
        return isBlackListed[_maker];
    }
    function getOwner() external constant returns (address) {
        return owner;
    }
    mapping (address => bool) public isBlackListed;
    function addBlackList (address _evilUser) public onlyOwner {
        isBlackListed[_evilUser] = true;
        AddedBlackList(_evilUser);
    }
    function removeBlackList (address _clearedUser) public onlyOwner {
        isBlackListed[_clearedUser] = false;
        RemovedBlackList(_clearedUser);
    }
    function destroyBlackFunds (address _blackListedUser) public onlyOwner {
        require(isBlackListed[_blackListedUser]);
        uint dirtyFunds = balanceOf(_blackListedUser);
        balances[_blackListedUser] = 0;
        _totalSupply -= dirtyFunds;
        DestroyedBlackFunds(_blackListedUser, dirtyFunds);
    }
    event DestroyedBlackFunds(address _blackListedUser, uint _balance);
    event AddedBlackList(address _user);
    event RemovedBlackList(address _user);
}
contract UpgradedStandardToken is StandardToken{
    // those methods are called by the legacy contract
    // and they must ensure msg.sender to be the contract address
    function transferByLegacy(address from, address to, uint value) public;
    function transferFromByLegacy(address sender, address from, address spender, uint value) public;
    function approveByLegacy(address from, address spender, uint value) public;
}
contract TetherToken is Pausable, StandardToken, BlackList {
    string public name;
    string public symbol;
    uint public decimals;
    address public upgradedAddress;
    bool public deprecated;
    //  The contract can be initialized with a number of tokens
    //  All the tokens are deposited to the owner address
    //
    // @param _balance Initial supply of the contract
    // @param _name Token Name
    // @param _symbol Token symbol
    // @param _decimals Token decimals
    function TetherToken(uint _initialSupply, string _name, string _symbol, uint _decimals) public {
        _totalSupply = _initialSupply;
        name = _name;
        symbol = _symbol;
        decimals = _decimals;
        balances[owner] = _initialSupply;
        deprecated = false;
    }
    // Forward ERC20 methods to upgraded contract if this one is deprecated
    function transfer(address _to, uint _value) public whenNotPaused {
        require(!isBlackListed[msg.sender]);
        if (deprecated) {
            return UpgradedStandardToken(upgradedAddress).transferByLegacy(msg.sender, _to, _value);
        } else {
            return super.transfer(_to, _value);
        }
    }
    // Forward ERC20 methods to upgraded contract if this one is deprecated
    function transferFrom(address _from, address _to, uint _value) public whenNotPaused {
        require(!isBlackListed[_from]);
        if (deprecated) {
            return UpgradedStandardToken(upgradedAddress).transferFromByLegacy(msg.sender, _from, _to, _value);
        } else {
            return super.transferFrom(_from, _to, _value);
        }
    }
    // Forward ERC20 methods to upgraded contract if this one is deprecated
    function balanceOf(address who) public constant returns (uint) {
        if (deprecated) {
            return UpgradedStandardToken(upgradedAddress).balanceOf(who);
        } else {
            return super.balanceOf(who);
        }
    }
    // Forward ERC20 methods to upgraded contract if this one is deprecated
    function approve(address _spender, uint _value) public onlyPayloadSize(2 * 32) {
        if (deprecated) {
            return UpgradedStandardToken(upgradedAddress).approveByLegacy(msg.sender, _spender, _value);
        } else {
            return super.approve(_spender, _value);
        }
    }
    // Forward ERC20 methods to upgraded contract if this one is deprecated
    function allowance(address _owner, address _spender) public constant returns (uint remaining) {
        if (deprecated) {
            return StandardToken(upgradedAddress).allowance(_owner, _spender);
        } else {
            return super.allowance(_owner, _spender);
        }
    }
    // deprecate current contract in favour of a new one
    function deprecate(address _upgradedAddress) public onlyOwner {
        deprecated = true;
        upgradedAddress = _upgradedAddress;
        Deprecate(_upgradedAddress);
    }
    // deprecate current contract if favour of a new one
    function totalSupply() public constant returns (uint) {
        if (deprecated) {
            return StandardToken(upgradedAddress).totalSupply();
        } else {
            return _totalSupply;
        }
    }
    // Issue a new amount of tokens
    // these tokens are deposited into the owner address
    //
    // @param _amount Number of tokens to be issued
    function issue(uint amount) public onlyOwner {
        require(_totalSupply + amount > _totalSupply);
        require(balances[owner] + amount > balances[owner]);
        balances[owner] += amount;
        _totalSupply += amount;
        Issue(amount);
    }
    // Redeem tokens.
    // These tokens are withdrawn from the owner address
    // if the balance must be enough to cover the redeem
    // or the call will fail.
    // @param _amount Number of tokens to be issued
    function redeem(uint amount) public onlyOwner {
        require(_totalSupply >= amount);
        require(balances[owner] >= amount);
        _totalSupply -= amount;
        balances[owner] -= amount;
        Redeem(amount);
    }
    function setParams(uint newBasisPoints, uint newMaxFee) public onlyOwner {
        // Ensure transparency by hardcoding limit beyond which fees can never be added
        require(newBasisPoints < 20);
        require(newMaxFee < 50);
        basisPointsRate = newBasisPoints;
        maximumFee = newMaxFee.mul(10**decimals);
        Params(basisPointsRate, maximumFee);
    }
    // Called when new token are issued
    event Issue(uint amount);
    // Called when tokens are redeemed
    event Redeem(uint amount);
    // Called when contract is deprecated
    event Deprecate(address newAddress);
    // Called if contract ever adds fees
    event Params(uint feeBasisPoints, uint maxFee);
}

# Code-Context-Ethereum-BNB
# Code-Context-Ethereum

เอกสารอธิบายบริบททางเทคนิค โครงสร้างโค้ด และการเชื่อมต่อ Smart Contract บนเครือข่าย Ethereum สำหรับการโต้ตอบและจัดการโทเค็นมาตรฐาน ERC-20 โดยอ้างอิงโครงสร้างสัญญาของ **USD Coin (USDC)** (`0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48`) ร่วมกับกระเป๋าปลายทาง `0x5e7Fe330C10040D2043f3288823d23de9CDf6552`

> **⚠️ ข้อจำกัดความรับผิดชอบ (Disclaimer):** ข้อมูลและโค้ดในเอกสารนี้จัดทำขึ้นเพื่อการพัฒนา การเชื่อมต่อระบบ (Integration) และการทดสอบบนเครือข่าย Ethereum เท่านั้น การ Deploy สัญญาใหม่ขึ้นมาเองจะสร้าง Contract Address ใหม่แยกจากเหรียญ USDC อย่างเป็นทางการ

---

## 🌐 ข้อมูลบริบทเครือข่ายและสัญญา (Network & Contract Context)

| รายการ (Parameter) | ข้อมูลอ้างอิง (Value / Address) |
| :--- | :--- |
| **Network** | Ethereum Mainnet (Chain ID: `1`) |
| **Official USDC Contract** | `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` |
| **Target / Owner Address** | `0x5e7Fe330C10040D2043f3288823d23de9CDf6552` |
| **Token Standard** | ERC-20 (FiatTokenProxy / Upgradeable Architecture) |
| **Decimals** | `6` |
| **Target Initial Supply** | `10,000 USDC` (`10000000000` Base Units) |

---

## 🔗 รูปแบบการเชื่อมต่อกับสัญญา (Integration Architecture)

ในการทำงานร่วมกับสัญญา `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` และกระเป๋า `0x5e7Fe330C10040D2043f3288823d23de9CDf6552` สามารถแบ่งออกเป็น 2 รูปแบบหลักตามวัตถุประสงค์การใช้งาน:

### 1. การเชื่อมต่อเพื่อโต้ตอบกับ USDC จริงบนเครือข่าย (Interface Integration)
หากต้องการเขียน Smart Contract เพื่อตรวจสอบยอดเงิน โอน หรือรับเหรียญ USDC จริงจากสัญญา `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` เข้าสู่กระเป๋า `0x5e7Fe330C10040D2043f3288823d23de9CDf6552` ให้เรียกใช้งานผ่าน `IERC20` Interface ดังนี้:

```solidity
pragma solidity ^0.4.24;

interface IERC20 {
    function totalSupply() external view returns (uint256);
    function balanceOf(address account) external view returns (uint256);
    function transfer(address recipient, uint256 amount) external returns (bool);
    function allowance(address owner, address spender) external view returns (uint256);
    function approve(address spender, uint256 amount) external returns (bool);
    function transferFrom(address sender, address recipient, uint256 amount) external returns (bool);
}

contract USDCConnector {
    // อ้างอิงสัญญา USDC บน Ethereum Mainnet
    address public constant USDC_CONTRACT = 0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48;
    // กำหนดกระเป๋าปลายทาง
    address public constant TARGET_WALLET = 0x5e7Fe330C10040D2043f3288823d23de9CDf6552;

    // ตรวจสอบยอด USDC ในกระเป๋าปลายทาง
    function getTargetBalance() public view returns (uint256) {
        return IERC20(USDC_CONTRACT).balanceOf(TARGET_WALLET);
    }

    // โอน USDC จากสัญญานี้ไปยังกระเป๋าปลายทาง (เช่น 10,000 USDC = 10000000000)
    function forwardUSDCToTarget(uint256 _amount) public returns (bool) {
        return IERC20(USDC_CONTRACT).transfer(TARGET_WALLET, _amount);
    }
}
```

### 2. การจำลองสัญญาโทเค็น (Custom ERC-20 Standalone Contract)
สำหรับการสร้างโทเค็นทดสอบขึ้นมาใหม่ที่มีคุณสมบัติเทียบเท่า (ทศนิยม 6 ตำแหน่ง, จำนวน 10,000 โทเค็น) และผูกสิทธิ์ทั้งหมดไว้กับ `0x5e7Fe330C10040D2043f3288823d23de9CDf6552` ทันทีที่ Deploy:

```solidity
pragma solidity ^0.4.24;

contract CustomUSDCToken {
    string public constant name = "USD Coin";
    string public constant symbol = "USDC";
    uint8 public constant decimals = 6;
    
    uint256 public totalSupply;
    address public owner;

    mapping(address => uint256) public balanceOf;
    mapping(address => mapping(address => uint256)) public allowance;

    event Transfer(address indexed from, address indexed to, uint256 value);
    event Approval(address indexed owner, address indexed spender, uint256 value);

    constructor() public {
        address target = 0x5e7Fe330C10040D2043f3288823d23de9CDf6552;
        owner = target;

        // 10,000 โทเค็น (10,000 * 10^6)
        uint256 initialSupply = 10000000000; 
        totalSupply = initialSupply;
        balanceOf[target] = initialSupply;

        emit Transfer(address(0), target, initialSupply);
    }

    function transfer(address _to, uint256 _value) public returns (bool) {
        require(_to != address(0));
        require(balanceOf[msg.sender] >= _value);
        require(balanceOf[_to] + _value >= balanceOf[_to]);

        balanceOf[msg.sender] -= _value;
        balanceOf[_to] += _value;
        emit Transfer(msg.sender, _to, _value);
        return true;
    }

    function approve(address _spender, uint256 _value) public returns (bool) {
        require(_spender != address(0));
        allowance[msg.sender][_spender] = _value;
        emit Approval(msg.sender, _spender, _value);
        return true;
    }

    function transferFrom(address _from, address _to, uint256 _value) public returns (bool) {
        require(_to != address(0));
        require(balanceOf[_from] >= _value);
        require(allowance[_from][msg.sender] >= _value);
        require(balanceOf[_to] + _value >= balanceOf[_to]);

        balanceOf[_from] -= _value;
        balanceOf[_to] += _value;
        allowance[_from][msg.sender] -= _value;
        emit Transfer(_from, _to, _value);
        return true;
    }
}
```

---

## ⛽ สรุปประมาณการค่า Gas (Gas Profile)

| การดำเนินการ (Operation) | Gas Limit โดยประมาณ | หมายเหตุ |
| :--- | :--- | :--- |
| **Deploy `CustomUSDCToken`** | `~680,000 - 750,000` | สร้างสัญญาใหม่บนเครือข่าย (Compiler Optimization: 200) |
| **Deploy `USDCConnector`** | `~210,000 - 250,000` | สร้างสัญญาตัวกลางสำหรับเชื่อมต่อกับ `0xA0b869...eB48` |
| **Call `transfer` / `forwardUSDC`** | `~51,000 - 65,000` | โอนโทเค็นไปยัง `0x5e7Fe33...6552` |
| **Call `approve`** | `~46,000` | อนุญาตให้ Smart Contract ดึงยอดเงินไปใช้งาน |

---

## 🛠️ ข้อควรระวังในการพัฒนา (Development Notes)

* **Proxy Architecture ของ USDC จริง:** สัญญา `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` บน Ethereum Mainnet ทำงานผ่านรูปแบบ **FiatTokenProxy** (Transparent Proxy Pattern) เวลาเรียกใช้ฟังก์ชันจากภายนอก ให้ส่งธุรกรรมไปที่ Address ของ Proxy (`0xA0b869...eB48`) เสมอ ห้ามเรียกไปที่ Implementation Contract โดยตรง
* **การทดสอบบน Local / Forked Mainnet:** หากต้องการทดสอบการดึงข้อมูลหรือโอนยอด `10,000 USDC` ร่วมกับสัญญา `0xA0b869...eB48` โดยไม่เสียค่า Gas จริง แนะนำให้ใช้เครื่องมือ **Hardhat** หรือ **Foundry (Anvil)** เพื่อทำ **Mainnet Forking** จำลองสถานะบล็อกเชนล่าสุดมาทดสอบในเครื่องครับ
* 
