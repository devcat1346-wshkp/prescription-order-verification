# Healthcare Order Medication Check

面向医护人员的脱敏医嘱/用药安全核对工作流。它逐字保留医嘱字段，整理药品、剂量、单位、途径、频次等可见信息，并把过敏、重复用药、相互作用或其他冲突转成供药师/开方者回答的核对问题。

这是记录与沟通辅助，不计算剂量、不修改医嘱、不诊断、不判断临床适宜性，也不替代药师、开方者、机构系统或双人核对流程。不得输入真实患者身份信息；使用占位符或合格去标识化资料。发现即时危险时，遵循所在机构的紧急升级流程。

安装：

```bash
npx skills add <owner>/<repo> --skill prescription-order-verification
```

运行时文件位于 `skills/prescription-order-verification/SKILL.md`。
