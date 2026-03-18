/**
 * @license
 * SPDX-License-Identifier: Apache-2.0
 */

import React, { useState, useEffect } from 'react';
import { 
  Calendar as CalendarIcon, 
  Clock, 
  User, 
  ChevronLeft, 
  ChevronRight, 
  Plus, 
  Trash2, 
  CheckCircle,
  School,
  Settings,
  BookOpen
} from 'lucide-react';
import { 
  format, 
  addDays, 
  startOfWeek, 
  isSameDay, 
  addWeeks, 
  subWeeks,
  parseISO,
  isBefore,
  startOfDay
} from 'date-fns';
import { motion, AnimatePresence } from 'motion/react';
import { cn } from './lib/utils';
import { DayOfWeek, TimeSlot, Consultation, TeacherAvailability } from './types';

const DAYS: DayOfWeek[] = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri'];
const DEFAULT_SLOTS: TeacherAvailability = {
  'Mon': [], 'Tue': [], 'Wed': [], 'Thu': [], 'Fri': []
};

export default function App() {
  const [view, setView] = useState<'student' | 'teacher'>('student');
  const [availability, setAvailability] = useState<TeacherAvailability>(() => {
    const saved = localStorage.getItem('teacher_availability');
    return saved ? JSON.parse(saved) : DEFAULT_SLOTS;
  });
  const [consultations, setConsultations] = useState<Consultation[]>(() => {
    const saved = localStorage.getItem('consultations');
    return saved ? JSON.parse(saved) : [];
  });
  const [selectedDate, setSelectedDate] = useState(new Date());
  const [bookingSlot, setBookingSlot] = useState<TimeSlot | null>(null);
  const [bookingForm, setBookingForm] = useState({ name: '', grade: '', topic: '' });

  useEffect(() => {
    localStorage.setItem('teacher_availability', JSON.stringify(availability));
  }, [availability]);

  useEffect(() => {
    localStorage.setItem('consultations', JSON.stringify(consultations));
  }, [consultations]);

  const addSlot = (day: DayOfWeek) => {
    const newSlot: TimeSlot = {
      id: Math.random().toString(36).substr(2, 9),
      day,
      startTime: '09:00',
      endTime: '10:00',
      isAvailable: true
    };
    setAvailability(prev => ({
      ...prev,
      [day]: [...prev[day], newSlot].sort((a, b) => a.startTime.localeCompare(b.startTime))
    }));
  };

  const removeSlot = (day: DayOfWeek, id: string) => {
    setAvailability(prev => ({
      ...prev,
      [day]: prev[day].filter(s => s.id !== id)
    }));
  };

  const updateSlot = (day: DayOfWeek, id: string, updates: Partial<TimeSlot>) => {
    setAvailability(prev => ({
      ...prev,
      [day]: prev[day].map(s => s.id === id ? { ...s, ...updates } : s)
        .sort((a, b) => a.startTime.localeCompare(b.startTime))
    }));
  };

  const handleBooking = (e: React.FormEvent) => {
    e.preventDefault();
    if (!bookingSlot) return;

    const newConsultation: Consultation = {
      id: Math.random().toString(36).substr(2, 9),
      slotId: bookingSlot.id,
      studentName: bookingForm.name,
      studentGrade: bookingForm.grade,
      topic: bookingForm.topic,
      date: selectedDate.toISOString(),
      status: 'pending'
    };

    setConsultations(prev => [...prev, newConsultation]);
    setBookingSlot(null);
    setBookingForm({ name: '', grade: '', topic: '' });
  };

  const getDaySlots = (date: Date) => {
    const dayName = format(date, 'EEE') as DayOfWeek;
    return availability[dayName] || [];
  };

  const isSlotBooked = (slotId: string, date: Date) => {
    return consultations.some(c => c.slotId === slotId && isSameDay(parseISO(c.date), date));
  };

  return (
    <div className="min-h-screen bg-[#F8F9FA] text-[#1A1A1A] font-sans">
      {/* Header */}
      <header className="bg-white border-b border-gray-200 sticky top-0 z-10">
        <div className="max-w-5xl mx-auto px-4 h-16 flex items-center justify-between">
          <div className="flex items-center gap-2">
            <div className="w-10 h-10 bg-indigo-600 rounded-xl flex items-center justify-center text-white">
              <School size={24} />
            </div>
            <h1 className="text-xl font-bold tracking-tight">상담 예약 시스템</h1>
          </div>
          <div className="flex bg-gray-100 p-1 rounded-lg">
            <button 
              onClick={() => setView('student')}
              className={cn(
                "px-4 py-1.5 rounded-md text-sm font-medium transition-all",
                view === 'student' ? "bg-white shadow-sm text-indigo-600" : "text-gray-500 hover:text-gray-700"
              )}
            >
              학생용
            </button>
            <button 
              onClick={() => setView('teacher')}
              className={cn(
                "px-4 py-1.5 rounded-md text-sm font-medium transition-all",
                view === 'teacher' ? "bg-white shadow-sm text-indigo-600" : "text-gray-500 hover:text-gray-700"
              )}
            >
              교사용
            </button>
          </div>
        </div>
      </header>

      <main className="max-w-5xl mx-auto px-4 py-8">
        {view === 'teacher' ? (
          <div className="space-y-8">
            <section className="bg-white rounded-2xl border border-gray-200 p-6 shadow-sm">
              <div className="flex items-center justify-between mb-6">
                <div>
                  <h2 className="text-lg font-bold flex items-center gap-2">
                    <Settings className="text-indigo-600" size={20} />
                    상담 가능 시간 설정 (공강 시간)
                  </h2>
                  <p className="text-sm text-gray-500 mt-1">요일별로 상담이 가능한 시간을 추가하세요.</p>
                </div>
              </div>

              <div className="grid grid-cols-1 md:grid-cols-5 gap-4">
                {DAYS.map(day => (
                  <div key={day} className="space-y-3">
                    <div className="flex items-center justify-between px-2">
                      <span className="font-bold text-indigo-600">{day}</span>
                      <button 
                        onClick={() => addSlot(day)}
                        className="p-1 hover:bg-indigo-50 rounded-full text-indigo-600 transition-colors"
                      >
                        <Plus size={18} />
                      </button>
                    </div>
                    <div className="space-y-2">
                      {availability[day].map(slot => (
                        <div key={slot.id} className="group bg-gray-50 border border-gray-200 rounded-xl p-3 space-y-2 relative">
                          <button 
                            onClick={() => removeSlot(day, slot.id)}
                            className="absolute -top-2 -right-2 p-1 bg-white border border-gray-200 rounded-full text-red-500 opacity-0 group-hover:opacity-100 transition-opacity shadow-sm"
                          >
                            <Trash2 size={14} />
                          </button>
                          <div className="flex flex-col gap-1">
                            <input 
                              type="time" 
                              value={slot.startTime}
                              onChange={(e) => updateSlot(day, slot.id, { startTime: e.target.value })}
                              className="text-xs bg-transparent border-none p-0 focus:ring-0 font-medium"
                            />
                            <span className="text-[10px] text-gray-400">to</span>
                            <input 
                              type="time" 
                              value={slot.endTime}
                              onChange={(e) => updateSlot(day, slot.id, { endTime: e.target.value })}
                              className="text-xs bg-transparent border-none p-0 focus:ring-0 font-medium"
                            />
                          </div>
                        </div>
                      ))}
                      {availability[day].length === 0 && (
                        <div className="h-20 border-2 border-dashed border-gray-100 rounded-xl flex items-center justify-center">
                          <span className="text-[10px] text-gray-400">시간 없음</span>
                        </div>
                      )}
                    </div>
                  </div>
                ))}
              </div>
            </section>

            <section className="bg-white rounded-2xl border border-gray-200 p-6 shadow-sm">
              <h2 className="text-lg font-bold flex items-center gap-2 mb-6">
                <BookOpen className="text-indigo-600" size={20} />
                신청된 상담 목록
              </h2>
              <div className="overflow-x-auto">
                <table className="w-full">
                  <thead>
                    <tr className="border-b border-gray-100">
                      <th className="text-left py-3 text-xs font-semibold text-gray-400 uppercase tracking-wider">날짜/시간</th>
                      <th className="text-left py-3 text-xs font-semibold text-gray-400 uppercase tracking-wider">학생 정보</th>
                      <th className="text-left py-3 text-xs font-semibold text-gray-400 uppercase tracking-wider">상담 주제</th>
                      <th className="text-left py-3 text-xs font-semibold text-gray-400 uppercase tracking-wider">상태</th>
                    </tr>
                  </thead>
                  <tbody className="divide-y divide-gray-50">
                    {consultations.sort((a, b) => a.date.localeCompare(b.date)).map(c => {
                      const allSlots = Object.values(availability).flat() as TimeSlot[];
                      const slot = allSlots.find(s => s.id === c.slotId);
                      return (
                        <tr key={c.id}>
                          <td className="py-4">
                            <div className="text-sm font-medium">{format(parseISO(c.date), 'yyyy.MM.dd')}</div>
                            <div className="text-xs text-gray-500">{slot?.startTime} - {slot?.endTime}</div>
                          </td>
                          <td className="py-4">
                            <div className="text-sm font-medium">{c.studentName}</div>
                            <div className="text-xs text-gray-500">{c.studentGrade}</div>
                          </td>
                          <td className="py-4">
                            <div className="text-sm text-gray-600">{c.topic}</div>
                          </td>
                          <td className="py-4">
                            <span className="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-yellow-100 text-yellow-800">
                              대기중
                            </span>
                          </td>
                        </tr>
                      );
                    })}
                    {consultations.length === 0 && (
                      <tr>
                        <td colSpan={4} className="py-12 text-center text-gray-400 text-sm">
                          아직 신청된 상담이 없습니다.
                        </td>
                      </tr>
                    )}
                  </tbody>
                </table>
              </div>
            </section>
          </div>
        ) : (
          <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
            {/* Calendar Column */}
            <div className="lg:col-span-1 space-y-6">
              <div className="bg-white rounded-2xl border border-gray-200 p-6 shadow-sm">
                <div className="flex items-center justify-between mb-6">
                  <h2 className="font-bold">날짜 선택</h2>
                  <div className="flex gap-1">
                    <button 
                      onClick={() => setSelectedDate(subWeeks(selectedDate, 1))}
                      className="p-1 hover:bg-gray-100 rounded-lg transition-colors"
                    >
                      <ChevronLeft size={20} />
                    </button>
                    <button 
                      onClick={() => setSelectedDate(addWeeks(selectedDate, 1))}
                      className="p-1 hover:bg-gray-100 rounded-lg transition-colors"
                    >
                      <ChevronRight size={20} />
                    </button>
                  </div>
                </div>
                
                <div className="grid grid-cols-7 gap-2 mb-2">
                  {['일', '월', '화', '수', '목', '금', '토'].map(d => (
                    <div key={d} className="text-center text-[10px] font-bold text-gray-400 uppercase">{d}</div>
                  ))}
                </div>
                
                <div className="grid grid-cols-7 gap-2">
                  {Array.from({ length: 7 }).map((_, i) => {
                    const date = addDays(startOfWeek(selectedDate), i);
                    const isSelected = isSameDay(date, selectedDate);
                    const isPast = isBefore(startOfDay(date), startOfDay(new Date()));
                    const isWeekend = date.getDay() === 0 || date.getDay() === 6;

                    return (
                      <button
                        key={i}
                        disabled={isPast || isWeekend}
                        onClick={() => setSelectedDate(date)}
                        className={cn(
                          "aspect-square rounded-xl flex flex-col items-center justify-center transition-all relative",
                          isSelected ? "bg-indigo-600 text-white shadow-lg shadow-indigo-200" : "hover:bg-gray-50",
                          (isPast || isWeekend) && "opacity-30 cursor-not-allowed"
                        )}
                      >
                        <span className="text-xs font-bold">{format(date, 'd')}</span>
                        {isSelected && <motion.div layoutId="dot" className="w-1 h-1 bg-white rounded-full mt-1" />}
                      </button>
                    );
                  })}
                </div>
              </div>

              <div className="bg-indigo-600 rounded-2xl p-6 text-white shadow-lg shadow-indigo-100">
                <h3 className="font-bold mb-2">상담 안내</h3>
                <p className="text-sm text-indigo-100 leading-relaxed">
                  선생님의 공강 시간에 맞춰 상담을 신청할 수 있습니다. 
                  원하는 날짜와 시간을 선택한 후 정보를 입력해 주세요.
                </p>
              </div>
            </div>

            {/* Slots Column */}
            <div className="lg:col-span-2 space-y-6">
              <div className="bg-white rounded-2xl border border-gray-200 p-6 shadow-sm min-h-[400px]">
                <div className="flex items-center justify-between mb-8">
                  <div>
                    <h2 className="text-xl font-bold">{format(selectedDate, 'yyyy년 MM월 dd일')}</h2>
                    <p className="text-sm text-gray-500 mt-1">예약 가능한 시간대입니다.</p>
                  </div>
                  <div className="flex items-center gap-2 text-sm font-medium text-indigo-600 bg-indigo-50 px-3 py-1 rounded-full">
                    <CalendarIcon size={16} />
                    {format(selectedDate, 'EEEE', { locale: undefined })}
                  </div>
                </div>

                <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  {getDaySlots(selectedDate).map(slot => {
                    const booked = isSlotBooked(slot.id, selectedDate);
                    return (
                      <button
                        key={slot.id}
                        disabled={booked}
                        onClick={() => setBookingSlot(slot)}
                        className={cn(
                          "group relative flex items-center justify-between p-4 rounded-2xl border transition-all text-left",
                          booked 
                            ? "bg-gray-50 border-gray-100 opacity-60 cursor-not-allowed" 
                            : "bg-white border-gray-200 hover:border-indigo-600 hover:shadow-md active:scale-[0.98]"
                        )}
                      >
                        <div className="flex items-center gap-4">
                          <div className={cn(
                            "w-12 h-12 rounded-xl flex items-center justify-center transition-colors",
                            booked ? "bg-gray-200 text-gray-400" : "bg-indigo-50 text-indigo-600 group-hover:bg-indigo-600 group-hover:text-white"
                          )}>
                            <Clock size={24} />
                          </div>
                          <div>
                            <div className="font-bold text-lg">{slot.startTime}</div>
                            <div className="text-xs text-gray-500">{slot.endTime} 까지</div>
                          </div>
                        </div>
                        {booked ? (
                          <span className="text-xs font-bold text-gray-400">예약됨</span>
                        ) : (
                          <div className="w-8 h-8 rounded-full border border-gray-200 flex items-center justify-center text-gray-300 group-hover:border-indigo-600 group-hover:text-indigo-600">
                            <Plus size={20} />
                          </div>
                        )}
                      </button>
                    );
                  })}
                  {getDaySlots(selectedDate).length === 0 && (
                    <div className="col-span-full py-20 flex flex-col items-center justify-center text-gray-400">
                      <Clock size={48} className="mb-4 opacity-20" />
                      <p>이날은 상담 가능한 시간이 없습니다.</p>
                    </div>
                  )}
                </div>
              </div>
            </div>
          </div>
        )}
      </main>

      {/* Booking Modal */}
      <AnimatePresence>
        {bookingSlot && (
          <div className="fixed inset-0 z-50 flex items-center justify-center p-4">
            <motion.div 
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0 }}
              onClick={() => setBookingSlot(null)}
              className="absolute inset-0 bg-black/40 backdrop-blur-sm"
            />
            <motion.div 
              initial={{ opacity: 0, scale: 0.95, y: 20 }}
              animate={{ opacity: 1, scale: 1, y: 0 }}
              exit={{ opacity: 0, scale: 0.95, y: 20 }}
              className="relative w-full max-w-md bg-white rounded-3xl shadow-2xl overflow-hidden"
            >
              <div className="p-8">
                <div className="flex items-center gap-4 mb-8">
                  <div className="w-12 h-12 bg-indigo-600 rounded-2xl flex items-center justify-center text-white">
                    <CalendarIcon size={24} />
                  </div>
                  <div>
                    <h3 className="text-xl font-bold">상담 신청하기</h3>
                    <p className="text-sm text-gray-500">{format(selectedDate, 'MM월 dd일')} {bookingSlot.startTime}</p>
                  </div>
                </div>

                <form onSubmit={handleBooking} className="space-y-5">
                  <div className="space-y-2">
                    <label className="text-xs font-bold text-gray-400 uppercase tracking-wider px-1">이름</label>
                    <div className="relative">
                      <User className="absolute left-4 top-1/2 -translate-y-1/2 text-gray-400" size={18} />
                      <input 
                        required
                        type="text" 
                        placeholder="홍길동"
                        value={bookingForm.name}
                        onChange={e => setBookingForm(prev => ({ ...prev, name: e.target.value }))}
                        className="w-full bg-gray-50 border-none rounded-2xl py-3.5 pl-12 pr-4 focus:ring-2 focus:ring-indigo-600 transition-all font-medium"
                      />
                    </div>
                  </div>

                  <div className="space-y-2">
                    <label className="text-xs font-bold text-gray-400 uppercase tracking-wider px-1">학년/반</label>
                    <input 
                      required
                      type="text" 
                      placeholder="3학년 1반"
                      value={bookingForm.grade}
                      onChange={e => setBookingForm(prev => ({ ...prev, grade: e.target.value }))}
                      className="w-full bg-gray-50 border-none rounded-2xl py-3.5 px-4 focus:ring-2 focus:ring-indigo-600 transition-all font-medium"
                    />
                  </div>

                  <div className="space-y-2">
                    <label className="text-xs font-bold text-gray-400 uppercase tracking-wider px-1">상담 주제</label>
                    <textarea 
                      required
                      placeholder="진로 상담, 고민 상담 등"
                      rows={3}
                      value={bookingForm.topic}
                      onChange={e => setBookingForm(prev => ({ ...prev, topic: e.target.value }))}
                      className="w-full bg-gray-50 border-none rounded-2xl py-3.5 px-4 focus:ring-2 focus:ring-indigo-600 transition-all font-medium resize-none"
                    />
                  </div>

                  <div className="flex gap-3 pt-4">
                    <button 
                      type="button"
                      onClick={() => setBookingSlot(null)}
                      className="flex-1 py-4 rounded-2xl font-bold text-gray-500 hover:bg-gray-50 transition-colors"
                    >
                      취소
                    </button>
                    <button 
                      type="submit"
                      className="flex-1 py-4 bg-indigo-600 rounded-2xl font-bold text-white shadow-lg shadow-indigo-200 hover:bg-indigo-700 active:scale-[0.98] transition-all"
                    >
                      신청 완료
                    </button>
                  </div>
                </form>
              </div>
            </motion.div>
          </div>
        )}
      </AnimatePresence>

      {/* Success Toast (Simplified) */}
      <AnimatePresence>
        {/* You could add a toast here if needed */}
      </AnimatePresence>
    </div>
  );
}
