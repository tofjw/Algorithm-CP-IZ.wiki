# Description
["River Crossing Puzzle"](https://en.wikipedia.org/wiki/River_crossing_puzzle) is one of well known puzzle. Its object is transport all items from one side of a river to another side with a boat under some constraints.
In a following puzzle, A farmer must transport a wolf, a goat, and a cabbage.

    Start:
    W|     |
    G|River|
    C|     |
    F|     |
    
    Goal:
     |     |W
     |River|G
     |     |C
     |     |F


Constraints are:

 * The farmer can carry only one item.
 * Don't leave the wolf and the goat. (the wolf would eat the goat)
 * Don't leave the goat and the cabbage. (the goat would eat the cabbage)

# Model

Assuming _N_ steps to transport all objects and represent state of puzzle at step _i_ (_i_ = 0, 1, ...).

Variables:

 * _w_<sub>_i_</sub> = { 0 wolf is left side, 1 wolf is right side }
 * _g_<sub>_i_</sub> = { 0 goat is left side, 1 goat is right side }
 * _c_<sub>_i_</sub> = { 0 cabbage is left side, 1 cabbage is right side }
 * _f_<sub>_i_</sub> = { 0 farmer is left side, 1 farmer is right side }
 * _r_<sub>w,_i_</sub> = { 1 if _w_<sub>_i_-1</sub> &ne; _w_<sub>_i_</sub>, 0 otherwise }
 * _r_<sub>g,_i_</sub> = { 1 if _g_<sub>_i_-1</sub> &ne; _g_<sub>_i_</sub>, 0 otherwise }
 * _r_<sub>c,_i_</sub> = { 1 if _c_<sub>_i_-1</sub> &ne; _c_<sub>_i_</sub>, 0 otherwise }

Constraints (about transport):

 * _r_<sub>w,_i_</sub> + _r_<sub>g,_i_</sub> + _r_<sub>c,_i_</sub> &le; 1 (farmer can transport one or zero item)
 * _w_<sub>_i_-1</sub> &ne; _w_<sub>_i_</sub> &rarr; _f_<sub>_i_-1</sub> = _w_<sub>_i_-1</sub> and _f_<sub>_i_</sub> = _w_<sub>_i_</sub> (wolf must be carried by farmer)
 * _g_<sub>_i_-1</sub> &ne; _g_<sub>_i_</sub> &rarr; _f_<sub>_i_-1</sub> = _g_<sub>_i_-1</sub> and _f_<sub>_i_</sub> = _g_<sub>_i_</sub> (goat must be carried by farmer)
 * _c_<sub>_i_-1</sub> &ne; _c_<sub>_i_</sub> &rarr; _f_<sub>_i_-1</sub> = _c_<sub>_i_-1</sub> and _f_<sub>_i_</sub> = _c_<sub>_i_</sub> (cabbage must be carried by farmer)

Constraints (eat-eaten relations must be prevented by farmer):

 * _w_<sub>_i_</sub> = _g_<sub>_i_</sub> &rarr; _w_<sub>_i_</sub> = _f_<sub>_i_</sub> 
 * _g_<sub>_i_</sub> = _c_<sub>_i_</sub> &rarr; _g_<sub>_i_</sub> = _f_<sub>_i_</sub> 

# Code

```perl
use strict;
use warnings;

use Algorithm::CP::IZ;

sub create_model {
    my $iz = shift;
    my $n = shift;

    # prepare variables represent states of each objects
    my @wolf = map { $iz->create_int(0, 1) } (0..$n);
    my @goat = map { $iz->create_int(0, 1) } (0..$n);
    my @cabbage = map { $iz->create_int(0, 1) } (0..$n);
    my @farmer = map { $iz->create_int(0, 1) } (0..$n);

    # first state
    $wolf[0]->Eq(0) or return;
    $goat[0]->Eq(0) or return;
    $cabbage[0]->Eq(0) or return;
    $farmer[0]->Eq(0) or return;

    # target state
    $wolf[$n]->Eq(1) or return;
    $goat[$n]->Eq(1) or return;
    $cabbage[$n]->Eq(1) or return;
    $farmer[$n]->Eq(1) or return;

    for my $i (0..$n) {
        # if wolf and goat are same side,
        # farmer bust be there.
        my $r1 = $iz->ReifEq($wolf[$i], $goat[$i]);
        my $r2 = $iz->ReifEq($wolf[$i], $farmer[$i]);
        $r1->Le($r2) or return;

        # if goat and cabbage are same side,
        # farmer bust be there.
        my $r3 = $iz->ReifEq($goat[$i], $cabbage[$i]);
        my $r4 = $iz->ReifEq($goat[$i], $farmer[$i]);
        $r3->Le($r4) or return;
    }

    for my $i (1..$n) {
        # only one object is selected from
        # wolf, goat, and cabbage.
        my $r1 = $iz->ReifNeq($wolf[$i - 1], $wolf[$i]);
        my $r2 = $iz->ReifNeq($goat[$i - 1], $goat[$i]);
        my $r3 = $iz->ReifNeq($cabbage[$i - 1], $cabbage[$i]);
        $iz->Add($r1, $r2, $r3)->Le(1) or return;

        # wolf must be moved with farmer.
        $r1->Le($iz->ReifEq($wolf[$i - 1], $farmer[$i - 1])) or return;
        $r1->Le($iz->ReifEq($wolf[$i], $farmer[$i])) or return;

        # goat must be moved with farmer.
        $r2->Le($iz->ReifEq($goat[$i - 1], $farmer[$i -1])) or return;
        $r2->Le($iz->ReifEq($goat[$i], $farmer[$i])) or return;

        # cabbage must be moved with farmer.
        $r3->Le($iz->ReifEq($cabbage[$i - 1], $farmer[$i - 1])) or return;
        $r3->Le($iz->ReifEq($cabbage[$i], $farmer[$i])) or return;
    }

    # return domain variabes if scuccess to set constraint
    return {
        wolf => \@wolf,
        goat => \@goat,
        cabbage => \@cabbage,
        farmer => \@farmer
    };
}


for (my $n = 1;; $n++) {
    my $iz = Algorithm::CP::IZ->new;

    # try to construct model in $n moves.
    my $model = create_model($iz, $n);
    next unless ($model);

    # get all domain variables in @vars
    my @vars = map { @{$model->{$_}}} qw(wolf goat cabbage farmer);

    if ($iz->search(\@vars)) {
        for my $i (0..$n) {
            print "$i: ";
            print join("",
                       ($model->{wolf}->[$i]->value == 0 ? "W" : ""),
                       ($model->{goat}->[$i]->value == 0 ? "G" : ""),
                       ($model->{cabbage}->[$i]->value == 0 ? "C" : ""),
                       ($model->{farmer}->[$i]->value == 0 ? "F" : ""));
            print " - ";
            print join("",
                       ($model->{wolf}->[$i]->value == 1 ? "W" : ""),
                       ($model->{goat}->[$i]->value == 1 ? "G" : ""),
                       ($model->{cabbage}->[$i]->value == 1 ? "C" : ""),
                       ($model->{farmer}->[$i]->value == 1 ? "F" : ""));
            print "\n";
            
        }

        last;
    }
}
```

Output:

    0: WGCF -
    1: WC - GF
    2: WCF - G
    3: W - GCF
    4: WGF - C
    5: G - WCF
    6: GF - WC
    7:  - WGCF

This means:
 * 0: First status
 * 1: Farmer brings Goat to right side.
 * 2: Farmer returns to left side.
 * 3: Farmer brings Cabbage to right side.
 * 4: Farmer brings Goat to left side.
 * 5: Farmer brings Wolf to right side.
 * 6: Farmer returns to left side.
 * 7: Farmer brings Goat to right side. (done.)
