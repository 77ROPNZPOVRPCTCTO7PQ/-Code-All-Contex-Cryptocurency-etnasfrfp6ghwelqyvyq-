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
