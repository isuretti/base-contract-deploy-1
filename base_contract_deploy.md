// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SelamChain {

    struct Mesaj {
        address gonderen;
        string icerik;
        uint256 zaman;
        uint256 oncekiId;
    }

    Mesaj[] public mesajlar;

    mapping(address => uint256) public sonSelam;
    mapping(bytes32 => bool) public kullanilmisMesaj;

    uint256 public constant BEKLEME_SURESI = 1 days;

    event YeniMesaj(
        uint256 indexed id,
        address indexed gonderen,
        uint256 oncekiId,
        string icerik,
        uint256 zaman
    );

    function selamYaz(string calldata icerik, uint256 oncekiId) external {
        require(bytes(icerik).length > 0, "Mesaj bos");
        require(bytes(icerik).length <= 120, "Cok uzun");

        // cooldown
        require(
            block.timestamp >= sonSelam[msg.sender] + BEKLEME_SURESI,
            "Bekle biraz"
        );

        // mesaj tekrar kontrol (basit anti-spam)
        bytes32 hash = keccak256(abi.encodePacked(icerik));
        require(!kullanilmisMesaj[hash], "Ayni mesaj kullanildi");

        // onceki mesaj kontrol (chain mantigi)
        if (mesajlar.length > 0) {
            require(oncekiId < mesajlar.length, "Gecersiz referans");
        }

        mesajlar.push(
            Mesaj({
                gonderen: msg.sender,
                icerik: icerik,
                zaman: block.timestamp,
                oncekiId: oncekiId
            })
        );

        kullanilmisMesaj[hash] = true;
        sonSelam[msg.sender] = block.timestamp;

        emit YeniMesaj(
            mesajlar.length - 1,
            msg.sender,
            oncekiId,
            icerik,
            block.timestamp
        );
    }

    function toplamMesaj() external view returns (uint256) {
        return mesajlar.length;
    }

    function mesajGetir(uint256 id)
        external
        view
        returns (
            address gonderen,
            string memory icerik,
            uint256 zaman,
            uint256 oncekiId
        )
    {
        Mesaj memory m = mesajlar[id];
        return (m.gonderen, m.icerik, m.zaman, m.oncekiId);
    }
}
