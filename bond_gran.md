# LIGGGHTS Flexible Fibers

## Bond Gran

### Command

```text
bond_type gran
bond_coeff ro ri Ybond Gbond damp_type damp_val(s) break_type break_val(s)
```

### Examples

```text
bond_type gran
bond_coeff 1.0 0.0 2.5e9 1.0e9 1 0.5 1 1.0e10 1.0e10

bond_type gran
bond_coeff 1.0 0.0 2.5e9 1.0e9 2 0.0 0.01 0.0 5 1.0e10 1.0e10
```

### Theory

The model