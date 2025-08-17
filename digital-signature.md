## Concept

数字签名就是用 非对称加密里的私钥，对一段数据的 摘要（hash 值） 进行加密，得到的结果。

流程：
1. 对原始数据（例如证书内容）做 哈希运算，得到一个固定长度的摘要。
2. 用 私钥对这个摘要进行加密 → 生成 数字签名。
3. 任何人拿到数据和签名后，可以用 对应的公钥 来解密签名，然后对数据再做一次哈希。
4. 如果两个摘要一致，说明：

  数据确实是由拥有私钥的人生成的（身份保证）。
  数据在传输过程中没有被篡改（完整性保证）。


## Demo 

```python

from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes
from cryptography.exceptions import exceptions

def generate_rsa_keys():
    """生成生成RSA密钥对（私钥用于签名，公钥用于验证）
    """
    private_key = rsa.generate_private_key(
        public_exponent=65537,  # 标准的公钥指数
        key_size=2048  # 密钥长度，2048位以上安全
    )
    public_key = private_key.public_key()
    return private_key, public_key

def sign_data(private_key, data):
    """
使用私钥对数据进行签名
    
    参数:
        private_key: 用于签名的私钥
        data: 需要签名的数据（字符串或字节）
    
    返回:
        生成的数字签名（字节形式）
    """
    # 确保数据是字节类型
    if isinstance(data, str):
        data = data.encode('utf-8')
    
    # 对数据进行签名：先哈希，再用私钥加密哈希结果
    signature = private_key.sign(
        data,
        # 填充方案
        padding.PSS(
            mgf=padding.MGF1(hashes.SHA256()),  # 掩码生成函数
            salt_length=padding.PSS.MAX_LENGTH
        ),
        hashes.SHA256()  # 哈希算法
    )
    return signature

def verify_signature(public_key, data, signature):
    """
使用公钥验证签名的有效性
    
    参数:
        public_key: 用于验证的公钥
        data: 需要验证的数据（字符串或字节）
        signature: 待验证的数字签名
    
    返回:
        布尔值：True表示验证通过，False表示验证失败
    """
    # 确保数据是字节类型
    if isinstance(data, str):
        data = data.encode('utf-8')
    
    try:
        # 验证签名：用公钥解密签名，与数据的哈希值比较
        public_key.verify(
            signature,
            data,
            padding.PSS(
                mgf=padding.MGF1(hashes.SHA256()),
                salt_length=padding.PSS.MAX_LENGTH
            ),
            hashes.SHA256()
        )
        return True
    except exceptions.InvalidSignature:
        return False

# 演示代码
if __name__ == "__main__":
    # 1. 生成密钥对
    private_key, public_key = generate_rsa_keys()
    print("已生成RSA密钥对")
    
    # 2. 原始数据
    original_data = "这是一份重要的文档，需要进行数字签名保护"
    print(f"\n原始数据: {original_data}")
    
    # 3. 生成数字签名
    signature = sign_data(private_key, original_data)
    print(f"\n数字签名 (十六进制): {signature.hex()}")
    
    # 4. 验证签名（正常情况）
    is_valid = verify_signature(public_key, original_data, signature)
    print(f"\n验证结果（原始数据）: {'有效' if is_valid else '无效'}")
    
    # 5. 验证被篡改的数据
    tampered_data = "这是一份被篡改过的文档"
    is_valid_tampered = verify_signature(public_key, tampered_data, signature)
    print(f"验证结果（被篡改数据）: {'有效' if is_valid_tampered else '无效'}")
    
    # 6. 尝试用错误的签名验证
    fake_signature = b"fake_signature_data"
    is_valid_fake = verify_signature(public_key, original_data, fake_signature)
    print(f"验证结果（伪造签名）: {'有效' if is_valid_fake else '无效'}")


``` 