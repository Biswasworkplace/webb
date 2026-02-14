# Aldol Condensation — Website-Ready Notes

**Topic:** Aldol Condensation  
**Level:** Beginner to exam-ready | **Exams:** CSIR-NET, GATE, GPAT, IIT-JAM, MSc, BSc

---

## 1. Introduction

**Aldol condensation** is a reaction where two carbonyl compounds (aldehydes or ketones) join to form a **β-hydroxy carbonyl** (aldol product). On heating or with acid, the same reaction often loses water to give an **α,β-unsaturated carbonyl** (enone). So you get **C–C bond formation** between the α-carbon of one carbonyl and the carbonyl carbon of another.

- **Why it matters:** Builds carbon chains, creates new stereocentres, and is the basis of many name reactions (e.g. Claisen, Robinson annulation).
- **Core idea:** One molecule acts as the **enolate** (nucleophile); the other stays as the **carbonyl** (electrophile). The nucleophile attacks the electrophile → aldol adduct → dehydration → enone.

**Memory trick:** *“Aldol = **Ald**ehyde (or ketone) + **ol** (alcohol); condensation = two molecules join and lose a small molecule (H₂O).”*

---

## 2. Reaction & Conditions

### General equation

```
    O                    O
    ‖                    ‖
R—CH₂—C—H  +  R'—CH₂—C—H   ——[base or acid]——>   R—CH₂—CH—CH—C—H
    (or ketone)   (or ketone)                         │    ‖
                                                     OH   R'
                                                    (aldol)
                                                    ——[Δ or acid]——>  α,β-unsaturated carbonyl (enone)
```

### Typical conditions

| Condition | Use |
|-----------|-----|
| **Dilute base** (NaOH, KOH, NaOEt) in **aqueous or aqueous–organic** solution | Favours **aldol addition** (β-hydroxy carbonyl); reversible. |
| **Base + heat** or **acid catalyst + heat** | Favours **aldol condensation** (dehydration to enone). |
| **Strong base** (LDA, NaH) in **anhydrous** solvent | Used when you want **specific enolate** (e.g. cross aldol with one partner as enolate). |
| **Acid (HCl, H₂SO₄, p-TsOH)** | Catalyses both aldol addition and dehydration; often used for cyclic/aromatic systems. |

**Exam point:** “Aldol **condensation**” in many exams means the **final enone** (after dehydration). “Aldol **reaction**” or “aldol **addition**” can mean only the β-hydroxy carbonyl step.

---

## 3. Mechanism (Stepwise, Arrow Logic in Words)

### Base-catalysed aldol (two identical aldehydes, e.g. acetaldehyde)

**Step 1 — Enolate formation**  
Base (e.g. OH⁻) takes the α-proton from one aldehyde. The C–H bond breaks; the pair of electrons stays on carbon, giving an **enolate ion**. The α-carbon is now nucleophilic.

**Step 2 — Nucleophilic attack**  
The enolate carbon attacks the **carbonyl carbon** of the second aldehyde. The π bond of C=O breaks; the pair goes to oxygen, which gets a negative charge. A new C–C bond forms → **alkoxide** (tetrahedral intermediate).

**Step 3 — Protonation**  
The alkoxide takes a proton from the solvent (or from the conjugate acid of the base) to give the **aldol product** (β-hydroxy aldehyde).

**Step 4 — Dehydration (condensation)**  
Base takes the β-hydroxy proton (or acid protonates OH and leaves as H₂O). The α–β bond helps push electrons; the β-OH leaves as water. A new π bond forms between α and β carbons → **enone** (α,β-unsaturated aldehyde).

**Arrow summary:**  
(1) Base → α-H (enolate).  
(2) Enolate C → carbonyl C (new C–C, alkoxide).  
(3) Alkoxide + H⁺ → β-hydroxy aldol.  
(4) Base takes β-H (or acid removes OH); elimination → enone.

### Acid-catalysed aldol (brief)

Acid protonates carbonyl O → enol forms by losing α-H to base. Enol attacks another protonated carbonyl → C–C bond; then deprotonation gives aldol. Acid promotes dehydration to enone (OH protonation → leaving group → enone).

---

## 4. Acidic vs Basic Aldol — Comparison (Table)

| Aspect | Base-catalysed aldol | Acid-catalysed aldol |
|--------|----------------------|----------------------|
| **Intermediate** | Enolate (resonance-stabilised anion) | Enol (neutral) |
| **Nucleophile** | Enolate carbon | Enol (C=C) β-carbon |
| **Electrophile** | Neutral carbonyl | Protonated carbonyl (more electrophilic) |
| **Reversibility** | Aldol addition is **reversible** | Often driven toward product |
| **Typical substrate** | Aldehydes (good); ketones (slower, need stronger base) | Aldehydes, ketones; works well for aromatic/cyclic |
| **Dehydration** | Base abstracts β-H; E1cb-like | Acid: OH protonation → E1 or E2 |
| **When preferred** | Most common in exams; control via enolate | When base-sensitive groups present or for specific stereochemistry |

**Exam shortcut:** Base = enolate; acid = enol. Base is more common for “aldol” in MCQs.

---

## 5. Cross Aldol vs Intramolecular Aldol

### Cross aldol (mixed aldol)

Two **different** carbonyl compounds react. Problem: four possible products (A+A, B+B, A+B, B+A) if both have α-H.

**Ways to control:**

- **Only one partner has α-H:** The one **without** α-H is the electrophile (e.g. formaldehyde, benzaldehyde). The other (with α-H) forms enolate and attacks. Example: PhCHO + CH₃CHO → PhCH=CHCHO (cinnamaldehyde-type).
- **Use a strong base (LDA) and add electrophile later:** Form enolate from one carbonyl only; then add the second carbonyl. Enolate is pre-formed → **one major product** (directed aldol).

**Exam trap:** “Cross aldol between acetaldehyde and propionaldehyde” without directed conditions → mixture. If the question says “LDA, then add aldehyde,” think **directed aldol**.

### Intramolecular aldol

One molecule has **two carbonyl groups** (e.g. a diketone). One part forms enolate; it attacks the **other carbonyl in the same molecule** → ring closure.

- **5- or 6-membered rings** are favoured (kinetic and thermodynamic).
- **Example:** A 1,4-dicarbonyl can give a 5-membered ring; a 1,5-dicarbonyl gives a 6-membered ring (e.g. Robinson-type rings).

**Comparison:**

| Type | Cross aldol | Intramolecular aldol |
|------|-------------|----------------------|
| **Partners** | Two different (or same) molecules | Two carbonyls in one molecule |
| **Product** | Open-chain or one new ring from two molecules | **Cyclic** aldol (one molecule → ring) |
| **Control** | Need directed conditions or one partner without α-H | Ring size (5 or 6 preferred) controls outcome |
| **Exam focus** | “Mixed aldol,” “directed aldol,” LDA | “Intramolecular aldol,” ring size, diketone |

---

## 6. Common Mistakes Students Make

1. **Confusing aldol *addition* vs *condensation*:** Addition = β-hydroxy carbonyl; condensation = after dehydration (enone). Many “aldol condensation” questions want the **enone**.
2. **Wrong nucleophile in cross aldol:** The species that has α-H and forms enolate is the **nucleophile**; the other carbonyl is the **electrophile**. Don’t reverse them.
3. **Ketone + ketone:** Thermodynamically unfavourable for addition (equilibrium back to reactants). Use strong base and/or drive dehydration. Don’t assume it works like aldehyde + aldehyde.
4. **Dehydration regiochemistry:** The **more substituted** double bond is usually favoured (Zaitsev-like). So the enone has the double bond between the α- and β-carbons of the original aldol.
5. **Using “aldol” for ester + ester:** That’s **Claisen** (or Dieckmann). Aldol = aldehyde and/or **ketone**.
6. **Stereochemistry:** Aldol can create up to two new chiral centres. Syn/anti selectivity depends on enolate geometry and conditions; don’t assume racemic unless stated.

---

## 7. Exam-Oriented Shortcuts

- **Product from “aldol”:** Often they want the **condensation product** (enone). Check if the question says “aldol product” (β-hydroxy) or “aldol condensation product” (enone).
- **Cross aldol with PhCHO or HCHO:** The aldehyde **without** α-H is the electrophile. Enolate from the other partner attacks → PhCH=CHR or RCH₂CH(OH)CH₂OH type (for HCHO).
- **Intramolecular aldol:** Count carbons between the two carbonyl carbons. 1,4-diketone → 5-membered ring; 1,5-diketone → 6-membered ring.
- **“Aldol” in a sentence:** If it says “base, then heat” or “condensation,” answer **enone**. If it says “cold dilute base,” think **β-hydroxy carbonyl**.
- **Name reaction link:** **Claisen** = ester enolate + ester. **Aldol** = aldehyde/ketone enolate + aldehyde/ketone. Don’t mix.

---

## 8. Five MCQs with Answers

**Q1.** In base-catalysed aldol condensation of acetaldehyde, the nucleophile is:  
(A) OH⁻  
(B) The carbonyl carbon of acetaldehyde  
(C) The enolate derived from acetaldehyde  
(D) Water  

**Answer: (C)**  
The base removes the α-proton to give an enolate; the **enolate carbon** is the nucleophile that attacks the carbonyl carbon of another molecule.

---

**Q2.** Cross aldol between benzaldehyde and acetaldehyde (dil. NaOH) gives mainly:  
(A) Mixture of four products  
(B) Cinnamaldehyde (PhCH=CHCHO)  
(C) Benzoin  
(D) Benzyl alcohol  

**Answer: (B)**  
Benzaldehyde has **no α-H**, so it cannot form enolate. It acts as the electrophile. Acetaldehyde forms enolate and attacks; after dehydration, the main product is **PhCH=CHCHO** (cinnamaldehyde).

---

**Q3.** Intramolecular aldol of 2,5-hexanedione (base) gives preferentially:  
(A) A 4-membered ring  
(B) A 5-membered ring  
(C) A 6-membered ring  
(D) An open-chain product  

**Answer: (B)**  
2,5-Hexanedione is a 1,4-dicarbonyl (C=O … C–C–C–C=O). Enolate from one carbonyl attacks the other → **5-membered ring** (including the new C–C bond). Five- and six-membered rings are favoured.

---

**Q4.** Acid-catalysed aldol uses as the key intermediate:  
(A) Enolate ion  
(B) Enol  
(C) Carbocation  
(D) Carbanion  

**Answer: (B)**  
Under acid, the carbonyl is protonated and the nucleophile is the **enol** (neutral). Base-catalysed aldol uses the **enolate**.

---

**Q5.** Aldol condensation is **not** suitable for:  
(A) Two molecules of acetaldehyde  
(B) Acetaldehyde + benzaldehyde  
(C) Two molecules of benzaldehyde  
(D) Acetone + benzaldehyde  

**Answer: (C)**  
Benzaldehyde has **no α-H**. Two molecules of benzaldehyde cannot form an enolate; no aldol. (Benzoin condensation is a different reaction.) (A), (B), and (D) can give aldol/condensation products.

---

## 9. One PYQ-Style Question with Solution

**Question (PYQ-style):**  
“When acetaldehyde is treated with dilute NaOH at room temperature, compound A is formed. On heating A with dilute acid, compound B is obtained. Identify A and B and write the mechanism for the formation of B from A.”  
**[CSIR-NET / GATE style]**

**Solution:**

- **A** = Aldol addition product: **3-hydroxybutanal** (CH₃CH(OH)CH₂CHO).  
  Two molecules of acetaldehyde react under dilute base; enolate attacks carbonyl → β-hydroxy aldehyde.

- **B** = Aldol condensation product (after dehydration): **crotonaldehyde** (CH₃CH=CHCHO), i.e. (E)-but-2-enal.

**Mechanism for A → B (dehydration):**  
Under acid, the β-OH is protonated → good leaving group (H₂O). The α-carbon has acidic protons; loss of H⁺ from α and loss of H₂O from β gives the conjugated system. Electron pair from the α–β C–C bond forms the π bond; water leaves. Result: **CH₃CH=CHCHO** (B).

*(In base: base abstracts the β-H; the α–β bond breaks, forming C=C and expelling OH⁻; same enone product.)*

---

## 10. Quick Revision Box

| Item | Point |
|------|--------|
| **What** | Two aldehydes/ketones → β-hydroxy carbonyl (aldol) → lose H₂O → α,β-unsaturated carbonyl (enone). |
| **Nucleophile (base)** | Enolate (from carbonyl with α-H). |
| **Electrophile** | Carbonyl carbon of the other molecule. |
| **Conditions** | Base (NaOH, NaOEt) or acid; heat favours condensation (enone). |
| **Cross aldol** | Use one partner without α-H (e.g. PhCHO) or directed enolate (e.g. LDA + carbonyl). |
| **Intramolecular** | Diketone → enolate attacks second carbonyl in same molecule → 5- or 6-membered ring. |
| **Acid vs base** | Base → enolate; acid → enol. Base-catalysed more common in exams. |
| **Don’t confuse** | Aldol = aldehyde/ketone; Claisen = ester + ester. |
| **Exam product** | “Aldol condensation” usually means the **enone** (α,β-unsaturated carbonyl). |

---

*End of notes. Use with [WEBSITE-OUTLINE](../../WEBSITE-OUTLINE.md) and [SYLLABUS-BREAKUP](../../syllabus/SYLLABUS-BREAKUP.md).*
