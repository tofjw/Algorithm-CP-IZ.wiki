#Description
["River Crossing Puzzle"](https://en.wikipedia.org/wiki/River_crossing_puzzle) is one of well known puzzle. Its object is transport all items from one side of a river to another side with a boat under some constraints.
In a following puzzle, A man must transport a wolf, a goat, and a cabbage.
Constraints are:

 * Only one item must be carried by the man.
 * Don't leave the wolf and the goat. (the wolf would eat the goat)
 * Don't leave the goat and the cabbage. (the goat would eat the cabbage)

#Code

```perl
use strict;
use warnings;

use Algorithm::CP::IZ;

sub create_model {
    my $iz = shift;
    my $N = shift;

    # prepare variables represent states of each objects
    my @wolf = map { $iz->create_int(0, 1) } (0..$N);
    my @goat = map { $iz->create_int(0, 1) } (0..$N);
    my @cabbage = map { $iz->create_int(0, 1) } (0..$N);
    my @man = map { $iz->create_int(0, 1) } (0..$N);

    # first state
    $wolf[0]->Eq(0) or return;
    $goat[0]->Eq(0) or return;
    $cabbage[0]->Eq(0) or return;
    $man[0]->Eq(0) or return;

    # target state
    $wolf[$N]->Eq(1) or return;
    $goat[$N]->Eq(1) or return;
    $cabbage[$N]->Eq(1) or return;
    $man[$N]->Eq(1) or return;

    for my $i (0..$N) {
        # if wolf and goat are same side,
        # man bust be there.
        my $r1 = $iz->ReifEq($wolf[$i], $goat[$i]);
        my $r2 = $iz->ReifEq($wolf[$i], $man[$i]);
        $r1->Le($r2) or return;

        # if goat and cabbage are same side,
        # man bust be there.
        my $r3 = $iz->ReifEq($goat[$i], $cabbage[$i]);
        my $r4 = $iz->ReifEq($goat[$i], $man[$i]);
        $r3->Le($r4) or return;
    }

    for my $i (1..$N) {
        # only one object is selected from
        # wolf, goat, and cabbage.
        my $r1 = $iz->ReifNeq($wolf[$i - 1], $wolf[$i]);
        my $r2 = $iz->ReifNeq($goat[$i - 1], $goat[$i]);
        my $r3 = $iz->ReifNeq($cabbage[$i - 1], $cabbage[$i]);
        $iz->Add($r1, $r2, $r3)->Le(1) or return;

        # wolf must be moved with man.
        $r1->Le($iz->ReifEq($wolf[$i - 1], $man[$i - 1])) or return;
        $r1->Le($iz->ReifEq($wolf[$i], $man[$i])) or return;

        # goat must be moved with man.
        $r2->Le($iz->ReifEq($goat[$i - 1], $man[$i -1])) or return;
        $r2->Le($iz->ReifEq($goat[$i], $man[$i])) or return;

        # cabbage must be moved with man.
        $r3->Le($iz->ReifEq($cabbage[$i - 1], $man[$i - 1])) or return;
        $r3->Le($iz->ReifEq($cabbage[$i], $man[$i])) or return;
    }

    # return domain variabes if scuccess to set constraint
    return {
        wolf => \@wolf,
        goat => \@goat,
        cabbage => \@cabbage,
        man => \@man
    };
}

for (my $n = 1;; $n++) {
    my $iz = Algorithm::CP::IZ->new;

    # try to construct model in $n moves.
    my $model = create_model($iz, $n);
    next unless ($model);

    # get all domain variables in @vars
    my @vars = map { @{$model->{$_}}} qw(wolf goat cabbage man);

    if ($iz->search(\@vars)) {
        for my $i (0..$n) {
            print "$i: ";
            print join("",
                       ($model->{wolf}->[$i]->value == 0 ? "W" : ""),
                       ($model->{goat}->[$i]->value == 0 ? "G" : ""),
                       ($model->{cabbage}->[$i]->value == 0 ? "C" : ""),
                       ($model->{man}->[$i]->value == 0 ? "M" : ""));
            print " - ";
            print join("",
                       ($model->{wolf}->[$i]->value == 1 ? "W" : ""),
                       ($model->{goat}->[$i]->value == 1 ? "G" : ""),
                       ($model->{cabbage}->[$i]->value == 1 ? "C" : ""),
                       ($model->{man}->[$i]->value == 1 ? "M" : ""));
            print "\n";
            
        }

        last;
    }
}
```

Output:

    0: WGCM -
    1: WC - GM
    2: WCM - G
    3: W - GCM
    4: WGM - C
    5: G - WCM
    6: GM - WC
    7:  - WGCM

This means:
 * 0: First status
 * 1: Man brings Goat to right side.
 * 2: Man returns to left side.
 * 3: Man brings Cabbage to right side.
 * 4: Man brings Goat to left side.
 * 5: Man brings Wolf to right side.
 * 6: Man returns to left side.
 * 7: Man brings Goat to right side. (done.)
