# dail_miniproject
//a small program with a bug that will need to get fixed using an ai assistant.
//calculates the weighted average of a student after reading all the grades and each coefficient.
program CalculNote;

const
  Max = 100;

type
  TNotes = array[1..Max] of real;

var
  Notes, Coefs: TNotes;
  i, N: integer;
  Somme, SommeCoefs, Moyenne: real;

begin
  Somme := 0;
  SommeCoefs := 0;

  writeln('Enter the number of subjects:');
  readln(N);

  for i := 1 to N do
  begin
    writeln('Enter grade ', i, ':');
    readln(Notes[i]);
  end;

  for i := 1 to N do
  begin
    writeln('Enter coefficient ', i, ':');
    readln(Coefs[i]);
  end;

  for i := 1 to N do
  begin
    Somme := Somme + Notes[i] * Coefs[N-i+1];
    SommeCoefs := SommeCoefs + Coefs[i];
  end;

  Moyenne := Somme / SommeCoefs;

  writeln('The final grade is: ', Moyenne:0:2);
end.
