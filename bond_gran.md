# LIGGGHTS Flexible Fibers

## Bond Style Gran Command

### Syntax

```text
bond_type gran
bond_coeff ro ri Ybond Gbond damp_type damp_val(s) break_type break_val(s)
```

### Examples

```text
bond_style gran
bond_coeff 1 1.0 0.0 1.5e9 1.0e9 1 1.0 0 0.01
bond_coeff 1 1.0 0.0 1.5e9 1.0e9 1 1.0 1 1.5e6 1.0e6
bond_coeff 1 1.0 0.0 1.5e9 1.0e9 1 1.0 2 1.5e6 1.0e6 330.0
bond_coeff 1 1.0 0.0 1.5e9 1.0e9 2 0.0 0.01 0.0 1 1.5e6 1.0e6
bond_coeff 1 1.0 0.0 1.5e9 1.0e9 2 0.0 0.01 0.0 5 1.5e6 1.0e6
```

### Warning

This is a beta version... Be Carefull...

### Description

The *gran* bond style uses the following force and moment equation

![bond equation](https://github.com/schrummy14/LIGGGHTS_Flexible_Fibers/wiki/equations/bond_gran_1.jpg "Equation")

![bond equation](equations/bond_gran_1.jpg "Equation")
